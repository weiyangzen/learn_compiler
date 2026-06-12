# Research: sources/gcc/libstdc++-v3/libsupc++/new_handler.cc

## Purpose
Implements `std::set_new_handler` and `std::get_new_handler`, storing the process-global allocation failure callback with either lock-free atomics or a mutex fallback.

## Important APIs/Data Structures
Key exported or locally significant symbols are std::set_new_handler, std::get_new_handler. Visible dependencies include "new", <bits/atomic_lockfree_defines.h>, <ext/concurrence.h>. The important API surface is the exact global `operator new` overload this translation unit exports, plus `std::new_handler`/`std::bad_alloc` where retries or failure translation are needed.

## Control Flow
Setter/getter operations branch on whether pointer-sized atomics are always lock-free. The fast path uses atomic exchange/load; the fallback path serializes access through a mutex.

## Dependencies
Direct includes are "new", <bits/atomic_lockfree_defines.h>, <ext/concurrence.h>. Allocation files depend on `<new>` semantics, `std::new_handler`, and the presence or absence of hosted C allocation routines such as `malloc`, `aligned_alloc`, `posix_memalign`, or `_aligned_malloc`.

## Integration Points
This overload is part of the global allocation ABI that compiler-generated `new` expressions and user replacements must match exactly.

## Risks
The main risks are ABI mismatches between overloads, incorrect forwarding that bypasses a user replacement, and failure-path mistakes around `new_handler`, alignment constraints, or `nothrow` semantics.

## Test/Build Signals
Build validation is successful linkage of the global allocation symbols. Runtime checks should cover ordinary, array, aligned, and `nothrow` forms, user replacement interactions, zero-size allocation, and `new_handler` retry behavior.
