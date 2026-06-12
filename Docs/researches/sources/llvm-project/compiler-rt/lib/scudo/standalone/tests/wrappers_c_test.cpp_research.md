# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/wrappers_c_test.cpp

## Purpose
This file tests Scudo's C allocation wrappers as the process allocator: `malloc`, `calloc`, `realloc`, `reallocarray`, alignment APIs, sized/aligned free APIs, mallopt/mallinfo/malloc_info, heap iteration, disable/enable behavior, fork interactions, hooks, and overflow/error handling.

## Important APIs/Data Structures
Extern declarations cover `malloc_enable`, `malloc_disable`, `malloc_iterate`, `free_sized`, `free_aligned_sized`, `valloc`, and `pvalloc`. Hook contexts `AllocContext`, `DeallocContext`, and `ReallocContext` verify optional `__scudo_*_hook` callbacks. `ScudoWrappersCTest` provides hook verification helpers and invalidation. Tests also use `malloc_usable_size`, `posix_memalign`, `memalign`, `aligned_alloc`, `mallopt`, `mallinfo`, `mallinfo2`, and `malloc_info`.

## Control Flow
The tests allocate, verify alignment and usable size, write memory, free, and validate hook state. Death tests cover misaligned free, double free, invalid realloc of freed pointers, deadlock under `malloc_disable`, and fork while disabled. Overflow tests expect null and `errno` where appropriate. Alignment tests sweep many powers of two. Sized/aligned free tests vary platform expectations through macros. Iteration tests construct a page-boundary allocation and ensure `malloc_iterate` reports it once across adjacent ranges. Fork tests validate allocation in child and parent, plus disabled allocator behavior.

## Dependencies
The file includes `common.h`, `memtag.h`, `scudo/interface.h`, the unit test shim, libc allocation headers, `<unistd.h>`, and `<vector>`. Platform macros gate Fuchsia, Android, glibc, GWP-ASan, pvalloc/valloc, and mismatch-death expectations.

## Integration Points
This is the closest test to Scudo's public C ABI and allocator interposition behavior. It depends on default options from `scudo_unit_test_main.cpp`, optional hooks, global quarantine sizing, memory tagging untagging during iteration, and runtime mallopt option plumbing.

## Risks
Because every C allocation in the test binary uses Scudo, gtest and library allocations can interact with expected allocator state. Death tests involving double free or disabled malloc are sensitive to quarantine and subprocess behavior. Fork and `/proc`/glibc-specific APIs are platform-sensitive.

## Test/Build Signals
Passing tests show public C wrapper semantics, hooks, errno behavior, mallopt/mallinfo/malloc_info, heap iteration, disable/enable, and fork handling are intact. Platform skips and macro-controlled death expectations are part of expected signal interpretation.
