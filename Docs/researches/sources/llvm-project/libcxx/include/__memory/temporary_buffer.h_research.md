# Research: sources/llvm-project/libcxx/include/__memory/temporary_buffer.h

## Purpose

Provides deprecated `get_temporary_buffer` and `return_temporary_buffer` support for pre-C++20 and opt-in C++20-removed modes.

## Important APIs/data structures

Defines `get_temporary_buffer<T>(ptrdiff_t)` returning `pair<T*, ptrdiff_t>` and `return_temporary_buffer<T>(T*)`. Both are marked deprecated in C++17 and are conditionally excluded unless old or compatibility modes are enabled.

## Control flow

Allocation delegates to `__allocate_unique_temporary_buffer`, copies the pointer and actual count out of the unique-buffer deleter, releases ownership, and returns the raw pair. Return wraps the raw pointer in `__unique_temporary_buffer` so the custom deleter releases the block.

## Dependencies

Depends on `ptrdiff_t`, `pair`, and `__memory/unique_temporary_buffer.h`. Availability is controlled by `_LIBCPP_STD_VER` and `_LIBCPP_ENABLE_CXX20_REMOVED_TEMPORARY_BUFFER`.

## Integration points

This header backs legacy `<memory>` temporary-buffer APIs while keeping allocation and cleanup policy centralized in `unique_temporary_buffer`.

## Risks

The API exposes raw ownership, so mismatched return, leaked pointers, or count loss are inherent hazards. The compatibility macro boundary is also risky because removed-standard APIs must not appear in normal C++20-and-later builds unless explicitly enabled.

## Test/build signals

Build signals are deprecation diagnostics in C++17, absence by default in C++20 and later, and successful compatibility builds when the removal macro is enabled. Runtime signals include correct smaller-than-requested allocation reporting and no leaks when returned.
