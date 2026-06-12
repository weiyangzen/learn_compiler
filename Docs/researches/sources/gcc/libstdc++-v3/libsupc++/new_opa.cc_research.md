# Research: sources/gcc/libstdc++-v3/libsupc++/new_opa.cc

## Purpose
Implements one overload in the global allocation family. This file exists so the C++ ABI exports the exact `operator new` variant required by the language mode and allocation form.

## Important APIs/Data Structures
Key exported or locally significant symbols are operator new, operator delete. Visible dependencies include <bits/c++config.h>, <stdlib.h>, <stdint.h>, <bit>, "new", <malloc.h>. The important API surface is the exact global `operator new` overload this translation unit exports, plus `std::new_handler`/`std::bad_alloc` where retries or failure translation are needed.

## Control Flow
The overload either forwards directly to another `operator new` form or wraps the canonical allocator in `try`/`catch` or alignment-normalization logic so the language-mandated ABI signature behaves correctly.

## Dependencies
Direct includes are <bits/c++config.h>, <stdlib.h>, <stdint.h>, <bit>, "new", <malloc.h>. Allocation files depend on `<new>` semantics, `std::new_handler`, and the presence or absence of hosted C allocation routines such as `malloc`, `aligned_alloc`, `posix_memalign`, or `_aligned_malloc`.

## Integration Points
This overload is part of the global allocation ABI that compiler-generated `new` expressions and user replacements must match exactly.

## Risks
The main risks are ABI mismatches between overloads, incorrect forwarding that bypasses a user replacement, and failure-path mistakes around `new_handler`, alignment constraints, or `nothrow` semantics.

## Test/Build Signals
Build validation is successful linkage of the global allocation symbols. Runtime checks should cover ordinary, array, aligned, and `nothrow` forms, user replacement interactions, zero-size allocation, and `new_handler` retry behavior.
