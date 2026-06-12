# Research: sources/llvm-project/libcxxabi/src/stdlib_new_delete.cpp

## Purpose
`stdlib_new_delete.cpp` supplies weak, overridable global `operator new` and `operator delete` definitions for libc++abi. The implementation is intentionally copied from libc++'s `new.cpp` so allocation behavior is consistent between the ABI runtime and the C++ standard library.

## Important APIs/Data Structures
The file defines throwing and nothrow scalar allocation operators, array allocation operators, matching delete operators, and optional aligned allocation/deallocation operators under `_LIBCPP_HAS_LIBRARY_ALIGNED_ALLOCATION`.

Internal helpers are `operator_new_impl(std::size_t size)`, `operator_new_aligned_impl(std::size_t size, std::align_val_t alignment)`, `__throw_bad_alloc_shim()`, and `_LIBCPP_ASSERT_SHIM`. The public operators are marked either `OVERRIDABLE_FUNCTION` or `[[gnu::weak]]` so user programs can replace them with strong definitions.

## Control Flow
`operator_new_impl` normalizes zero-size allocations to one byte, calls `std::malloc`, and loops through `std::get_new_handler()` while allocation fails and a handler exists. Throwing `operator new` calls this helper and throws or aborts through `__throw_bad_alloc_shim` if the result remains null.

Nothrow allocation either calls the throwing operator inside a catch-all block when exceptions are enabled, or calls the implementation helper directly when exceptions are disabled. In no-exception builds, optional override-detection assertions catch configurations where a throwing operator was overridden but the corresponding nothrow operator was not.

Delete operators delegate to `std::free` for ordinary storage or `std::__libcpp_aligned_free` for aligned storage. Sized and nothrow deletes forward to the base delete forms. Aligned allocation ensures at least pointer-size alignment before using `std::__libcpp_aligned_alloc`.

## Dependencies
The file includes `__cxxabi_config.h`, `abort_message.h`, libc++ internal `"include/aligned_alloc.h"`, libc++ internal `"include/overridable_function.h"`, `<cstddef>`, `<cstdlib>`, and `<new>`.

It depends on configuration macros `_THROW_BAD_ALLOC`, `_LIBCPP_HAS_EXCEPTIONS`, `_LIBCXXABI_NO_EXCEPTIONS`, `_LIBCPP_CAN_DETECT_OVERRIDDEN_FUNCTION`, and `_LIBCPP_HAS_LIBRARY_ALIGNED_ALLOCATION`. It also depends on libc++ helpers `std::__libcpp_aligned_alloc`, `std::__libcpp_aligned_free`, and optionally `std::__is_function_overridden`.

## Integration Points
These operators are global runtime allocation symbols used by any C++ code linked against libc++abi when the program does not provide stronger replacements. `std::bad_alloc` from `stdlib_exception.cpp` is thrown on allocation failure when exceptions are enabled, while `__abort_message` handles failure in no-exception mode.

The file integrates with libc++ build configuration and must stay synchronized with libc++'s allocation implementation. It also integrates with platform/linker semantics for weak functions and with C++17 aligned allocation support.

## Risks
The biggest behavioral risk is divergence from libc++'s `new.cpp`, since this file states that the copied section should remain exact. Exception/no-exception configuration disagreement is guarded by preprocessor errors, but any macro mismatch can still break allocation semantics.

Weak symbol behavior is platform-sensitive, and replacing only one member of an allocation overload family can produce incorrect nothrow behavior in no-exception builds. Aligned allocation is sensitive to size/alignment contracts of `std::__libcpp_aligned_alloc` and to matching frees.

## Test/Build Signals
Build signals include the sanity preprocessor checks passing and successful compilation under exception-enabled, exception-disabled, and aligned-allocation configurations. Link signals include global new/delete symbols resolving and remaining overridable by user-provided strong definitions.

Runtime signals should cover zero-size allocation returning non-null storage, new-handler retry behavior, throwing `std::bad_alloc` when allocation fails with exceptions enabled, abort behavior when exceptions are disabled, nothrow operators returning null on failure, and aligned allocations being freed by the aligned delete paths.
