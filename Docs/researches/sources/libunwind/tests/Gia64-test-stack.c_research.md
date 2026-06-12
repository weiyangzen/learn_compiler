# Research: sources/libunwind/tests/Gia64-test-stack.c

## Purpose
Inspects IA64 register-stack unwinding across deep recursion and multiple backing-store transitions.

## Important APIs/Data Structures
`unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_get_reg()`, and helper routines `touch_all()`/`flushrs()` from `ia64-test-stack.h` plus assembly sources.

## Control Flow
After `touch_all()` dirties a large stacked-register footprint, `do_unwind_tests()` walks each frame, optionally dumps IP/SP/BSP plus register values, and validates frame-size fields (`sof`, `sol`), saved locals, and expected NaT markers at specific stack depths.

## Dependencies
Uses [ia64-test-stack.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/tests/ia64-test-stack.h) and its matching assembly helpers.

## Integration Points
Built as `Gia64-test-stack` in `tests/Makefile.am`; `Lia64-test-stack.c` provides the local-only mirror.

## Risks
This is tightly bound to IA64 frame-layout semantics and expects exact `sof`/`sol` values, so compiler or assembly-helper changes can invalidate the test assumptions.

## Test/Build Signals
Direct IA64 arch test target in `Makefile.am`.
