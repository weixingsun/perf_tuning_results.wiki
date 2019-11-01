Cython has been used in almost all projects, because of the performance benefit of translating Python to C.
So let's have a look at the performance metrics 

Again, a very simple fibo benchmark written in python:

`def fibonacci_cy(n):

    a,b = 0,1

    for _ in range (1,n):

        a,b = b,a+b

    return b`

# Environment: 

CPU: Intel 8180 2.5GHz (only bind to 1 lcore)

OS: RHEL7.5 (Meltdown & Spectre variant 3 patched)

test/python/fib.pyx #define func

test/python/main.py  #main.py

# Test result:

Python: 8.02360 seconds 1.000x

Cython: 7.90431 seconds 1.015x

# Wait a minute, No difference, what is on my CPU?

# Profile:

![perf malloc](https://github.com/weixingsun/perf_tuning_results/blob/master/test/python/python_fibo.PNG)
![perf eval](https://github.com/weixingsun/perf_tuning_results/blob/master/test/python/python_fibo2.PNG)

x_add function takes all cpu cycles, but the root cause is creating objects PyObject_Malloc, and eval objects _PyEval_EvalFrameDefault

# Ah, replace python object by c variable, 

`def fibonacci_cy_styping(int n):

    cdef int _

    cdef int a=0, b=1

    for _ in range(1, n):

        a, b = b, a + b

    return b`

# Test again:

Python: 8.02360 seconds 1.000x

Cython: 7.90431 seconds 1.015x

Static: 0.00057 seconds 14133.495x

# Conclusion:

I never thought objects operations are slow as this, 
is that meaning we should get rid of objects in python ?