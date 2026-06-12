# Research: sources/libunwind/tests/test-setjmp.c

## Purpose
Portable setjmp/sigsetjmp regression test that checks register restoration, value propagation, and signal-mask semantics across longjmp paths.

## Important APIs/Data Structures
- local entry points: raise_longjmp, test_setjmp, raise_siglongjmp, test_sigsetjmp, sighandler, main

## Control Flow
The program runs several independent subtests: plain `setjmp`/`longjmp`, `sigsetjmp(...,0)`, and `sigsetjmp(...,1)` with signal delivery. Each branch mutates saved state, forces a jump or signal, then compares the resulting values and signal masks against expected postconditions before accumulating failures.

## Dependencies
- headers: "compiler.h", <setjmp.h>, <signal.h>, <stdio.h>, <stdlib.h>, <string.h>, <unistd.h>
- system/library features touched directly: sigsetjmp, siglongjmp, setjmp, longjmp, kill, signal, sigaction

## Integration Points
- Integration is narrow: this file mainly serves its local translation unit or build step.

## Risks
- Signal-based control flow is timing-sensitive and can produce flaky failures when handlers, alternate stacks, or masking semantics differ across libc or kernel versions.

## Test/Build Signals
- The file emits explicit success/failure strings, so log scraping can distinguish intended regressions from silent exits.
- Successful completion is primarily signaled by zero exit status.
