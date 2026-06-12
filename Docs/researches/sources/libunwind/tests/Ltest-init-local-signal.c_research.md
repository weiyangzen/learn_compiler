# Research: sources/libunwind/tests/Ltest-init-local-signal.c

## Purpose
Verifies that `unw_init_local2(..., UNW_INIT_SIGNAL_FRAME)` interprets a signal `ucontext` consistently with a fresh `unw_getcontext()` snapshot.

## Important APIs/Data Structures
`sigaction()`, `unw_getcontext()`, `unw_init_local()`, `unw_init_local2()`, `unw_step()`.

## Control Flow
Installs a `SIGSEGV` handler, deliberately faults through `foo(NULL)`, and in the handler computes two backtrace depths: one from the supplied signal `ucontext` via `unw_init_local2()`, and one from an ordinary `unw_getcontext()`. The test expects the signal-context trace to be exactly two frames shorter.

## Dependencies
Uses libunwind plus the helper in [Ltest-init-local-signal-lib.c](/home/sansha-2/Github/learn_compiler/sources/libunwind/tests/Ltest-init-local-signal-lib.c).

## Integration Points
Declared in `tests/Makefile.am` as `Ltest-init-local-signal`, linked against both `$(LIBUNWIND)` and `$(LIBUNWIND_local)`.

## Risks
The expected “minus two frames” relationship is an implementation detail of how the signal frame and helper are represented, so backend or compiler changes can shift it.

## Test/Build Signals
Direct check target in `Makefile.am` except on IA64.
