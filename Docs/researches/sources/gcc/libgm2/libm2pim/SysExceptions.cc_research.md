# Research: sources/gcc/libgm2/libm2pim/SysExceptions.cc

## Purpose
This file maps low-level Unix signals into GNU Modula-2 runtime exception callbacks. Its job is to install signal handlers for memory faults and floating-point traps and redirect those events into function pointers supplied by the Modula-2 runtime.

## Important APIs/Data Structures
The central API is `InitExceptionHandlers`, which accepts callback pointers for index, range, case, invalid-location, arithmetic, protection, system, coroutine, and generic exception handlers. Internal state is stored in three global `struct sigaction` instances (`sigbus`, `sigfpe`, `sigsegv`) plus a large set of static callback pointers such as `invalidlocProc`, `wholedivProc`, `realvalueProc`, and `indexProc`. Dispatch happens through the static helpers `sigbusDespatcher` and `sigfpeDespatcher`.

## Control Flow
`InitExceptionHandlers` caches the passed callbacks, configures `SA_SIGINFO` handlers, clears each mask with `sigemptyset`, and installs handlers for `SIGBUS`, `SIGSEGV`, and `SIGFPE` using `sigaction`. `sigbusDespatcher` treats `SIGBUS` and `SIGSEGV` identically and forwards `info->si_addr` to the invalid-location callback. `sigfpeDespatcher` inspects `info->si_code` and attempts to dispatch integer division, integer overflow, floating-point division, floating-point value faults, and subscript errors to the corresponding Modula-2 handlers. If `HAVE_SIGNAL_H` is absent, the exported initializer compiles to a no-op stub.

## Dependencies
The file depends on `config.h`, `m2rts.h`, `<signal.h>`, and optionally `<errno.h>`/`<sys/errno.h>` and `<stdio.h>` for diagnostics. It assumes POSIX-style `sigaction`, `siginfo_t`, and signal-code constants like `FPE_INTDIV` and `FPE_FLTINV`.

## Integration Points
This module is the boundary between Unix signal delivery and the gm2 runtime exception model. Other runtime components are expected to call `InitExceptionHandlers` early with handler functions that can translate signal addresses into language-level exceptions. Registration through `m2pim_M2RTS_RegisterModule` makes the module discoverable to the rest of libm2pim.

## Risks
The largest correctness risk is in `sigfpeDespatcher`, which uses `if (info->si_code | FPE_INTDIV)`-style tests. Those are bitwise OR operations, not equality or masked comparisons, so any nonzero constant can make unrelated branches appear true and trigger multiple callbacks for a single signal. Several stored callbacks such as `rangeProc`, `assignmentrangeProc`, `functionProc`, `complexvalueProc`, and others are never used by the current dispatchers, which suggests incomplete coverage. The handlers call arbitrary runtime callbacks from signal context, where async-signal-safety constraints are strict. The code also never restores previous handlers and only reports installation failures through `perror`.

## Test/Build Signals
Successful build requires usable POSIX signal support; otherwise only the stub path is compiled. There are no self-tests in the file, so meaningful validation would require integration tests that deliberately trigger `SIGSEGV`, `SIGBUS`, and several `SIGFPE` subcodes and confirm the expected Modula-2 exceptions fire exactly once. Constructor-based module registration is the only explicit build-time integration signal present in the source.
