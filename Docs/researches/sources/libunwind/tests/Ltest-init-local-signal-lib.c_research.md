# Research: sources/libunwind/tests/Ltest-init-local-signal-lib.c

## Purpose
Provides the faulting helper used by the `unw_init_local2()` signal-context test.

## Important APIs/Data Structures
`foo(volatile int *f)`.

## Control Flow
Dereferences a volatile pointer so the compiler cannot optimize away the memory access, reliably triggering `SIGSEGV` when called with `NULL`.

## Dependencies
Only uses `<stdio.h>` for the translation unit environment; its functional dependency is really the caller in `Ltest-init-local-signal.c`.

## Integration Points
Built together with `Ltest-init-local-signal.c` as `Ltest_init_local_signal_SOURCES` in `tests/Makefile.am`.

## Risks
Its entire contract is side-effectful undefined behavior on purpose. If the compiler or platform stops producing a real fault here, the parent test loses its signal source.

## Test/Build Signals
Directly part of the `Ltest-init-local-signal` target in `Makefile.am`.
