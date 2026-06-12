# Research: sources/gcc/libgo/misc/cgo/testcshared/testdata/main4.c

## Purpose
This harness tests c-shared signal handling when a signal handler consumes more stack than a goroutine stack normally provides.

## Important APIs/Data Structures
Important items include `recur`, `ioHandler`, `segvHandler`, `jmp_buf`, dynamic loading of the shared library, and Go functions resolved from the library that provoke SIGIO or faults.

## Control Flow
The program installs C SIGIO and SIGSEGV/SIGBUS handlers, dynamically loads the shared library, resolves the needed Go entry points, then drives scenarios where signals are delivered while Go code is active or faults occur on C threads, using `longjmp` to recover from deliberate faults.

## Dependencies
It depends on `dlfcn`, POSIX signals, and the c-shared library exposing the expected testing hooks.

## Integration Points
This is the shared-library counterpart to the more directly linked c-archive signal stress tests.

## Risks
Signal handling plus dynamic loading plus `longjmp` is inherently delicate. Failures often appear as crashes or hangs rather than clean assertions.

## Test/Build Signals
The main signal is successful `-buildmode=c-shared` loading or symbol lookup plus the expected `PASS`/stderr checks in the C driver.
