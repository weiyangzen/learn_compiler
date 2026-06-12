# Research: sources/llvm-project/libcxx/src/new.cpp

## Purpose
This file provides the canonical libc++ definitions of global `operator new` and `operator delete` forms when libc++ is responsible for them. The definitions are weak/overridable so programs or other runtimes can provide stronger replacements.

## Important APIs/data structures
Important APIs include throwing and nothrow scalar `operator new`, array `operator new[]`, scalar and array `operator delete`, sized delete forms, and aligned allocation/deallocation forms when `_LIBCPP_HAS_LIBRARY_ALIGNED_ALLOCATION` is enabled. Internal helpers include `operator_new_impl`, `operator_new_aligned_impl`, `__throw_bad_alloc_shim`, and override-detection assertions for no-exception builds.

## Control flow
The file is compiled only when not using libstdc++ new/delete and not using the VCRuntime ABI. Allocation helpers normalize size zero to one byte, call `malloc` or libc++ aligned allocation, and repeatedly invoke the current `std::new_handler` on failure until allocation succeeds or no handler remains. Throwing new calls the helper and throws `bad_alloc` through the shim if it returns null. Nothrow new calls the throwing form inside a catch block when exceptions are enabled; in no-exception builds it calls the helper directly and asserts if an overridable throwing form was replaced without a matching nothrow replacement. Delete forms forward to `free`, aligned free, or simpler delete overloads.

## Dependencies
The file depends on libc++ aligned allocation helpers, overridable-function attributes and detection, `<new>`, `<cstdlib>`, `<cstddef>`, and assertions. It also depends on `std::get_new_handler()` and `std::__throw_bad_alloc()` definitions from companion files or the ABI runtime.

## Integration points
All default C++ dynamic allocation routes through these operators unless a program or platform runtime overrides them. PMR `new_delete_resource`, allocator internals, containers, exception paths, and language-level `new` expressions integrate with these symbols.

## Risks
Global new/delete are ABI-sensitive and interposeable; changing attributes or signatures can break overrides. No-exception builds have a narrow contract around nothrow behavior and override detection. Aligned allocation must respect minimum alignment and free with the matching aligned deallocator. This code is copied into libc++abi, so divergence can create runtime inconsistencies.

## Test/build signals
Signals include allocation failure tests with `new_handler`, zero-size allocation tests, nothrow behavior with and without exceptions, aligned new/delete tests, sized-delete ABI tests, override/interposition tests, and builds under libstdc++, libc++abi, VCRuntime, and plain libc++ ownership configurations.
