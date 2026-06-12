# Research: sources/llvm-project/libcxxabi/test/test_fallback_malloc.pass.cpp

## Purpose
Directly tests libc++abi fallback emergency allocator used when normal allocation is unavailable during exception handling.

## Important APIs/Data Structures
Includes private `../src/fallback_malloc.cpp` with instrumentation, then calls `init_heap`, `fallback_malloc`, `fallback_free`, `is_fallback_ptr`, and `print_free_list`.

## Control Flow
The test allocates fixed, growing, and predefined size sequences until exhaustion, frees in allocation/reverse/alternate orders, and asserts fallback alignment.

## Dependencies
Direct includes/imports: cstdio, deque, cassert, inttypes.h, __thread/support.h, test_macros.h, ../src/fallback_malloc.cpp. Lit annotations: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: modules-build && no-threads. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
It includes a private source file and depends on allocator internals. Fragmentation, alignment, and free-list coalescing errors can only show up through these stress patterns.

## Test/Build Signals
Unsupported for older language modes and some module/no-thread combinations; output plus assertions reveal allocator behavior.
