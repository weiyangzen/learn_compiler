# Research: sources/libunwind/tests/Garm64-test-sve-signal.c

## Purpose
Validates that unwinding from an AArch64 signal handler still works when SVE vector state has expanded the signal frame.

## Important APIs/Data Structures
`signal()`, `kill()`, `unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_is_signal_frame()`, `unw_get_proc_name()`, `sv*` SVE intrinsics.

## Control Flow
If SVE support is unavailable the test returns `77` to signal skip. Otherwise `square()` and `sum()` keep SVE registers live, `sum()` sends `SIGUSR1`, and the handler walks upward expecting the exact symbol sequence `signal_frame -> kill -> sum -> square -> main` before exiting with success.

## Dependencies
Depends on `<arm_sve.h>` and libunwind APIs.

## Integration Points
Named as `Garm64-test-sve-signal` in `tests/Makefile.am`, built with `-fno-inline -march=native`, and linked against both `$(LIBUNWIND)` and `$(LIBUNWIND_local)`.

## Risks
The test is architecture- and compiler-feature-sensitive; symbol names and frame shapes can change if inlining or SVE configuration differs from expectations.

## Test/Build Signals
Direct check target in `Makefile.am`; the local-only mirror is `Larm64-test-sve-signal.c`.
