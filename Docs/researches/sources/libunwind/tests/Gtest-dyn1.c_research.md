# Research: sources/libunwind/tests/Gtest-dyn1.c

## Purpose
Tests dynamic registration of unwind information for cloned executable code.

## Important APIs/Data Structures
`_U_dyn_register()`, `_U_dyn_cancel()`, `_U_dyn_region_info_size()`, `_U_dyn_op_alias()`, `_U_dyn_op_stop()`, `flush_cache()`, `mprotect()`, `unw_step()`, `unw_is_signal_frame()`, `unw_get_proc_name()`.

## Control Flow
Copies a `template()` function into writable memory, marks it executable, registers synthetic dynamic unwind info that aliases the original code, and runs the clone. A signal handler then unwinds upward until it finds the signal frame and counts the frames below it, expecting a specific depth.

## Dependencies
Uses [flush-cache.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/tests/flush-cache.h), dynamic unwind-info APIs, and system memory-protection calls.

## Integration Points
Built as `Gtest-dyn1` with `flush-cache.S` and `flush-cache.h` in `tests/Makefile.am`. `Ltest-dyn1.c` is the local-only wrapper; IA64 has a separate dynamic-info test in `ia64-test-dyn1.c`.

## Risks
Dynamic code generation depends on executable-memory policy, cache flushing, and exact unwind-region descriptions. A stale alias region can make cloned code completely opaque to the unwinder.

## Test/Build Signals
Direct check target when enabled in `Makefile.am`; the IA64-specific analogue is `ia64-test-dyn1`.
