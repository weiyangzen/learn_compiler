# Research: sources/llvm-project/libcxx/include/__atomic/support/gcc.h

## Purpose

Implements libc++'s internal atomic backend using GCC/Clang `__atomic_*` builtins. It provides the same `__cxx_atomic_*` surface documented in `support.h` while translating libc++ memory orders to GCC integer constants.

## Important APIs and Data Structures

Defines `__cxx_atomic_base_impl<_Tp>` with raw `_Tp __a_value`, `__cxx_atomic_assign_volatile`, init, thread and signal fences, load/store/load_inplace, exchange, strong and weak compare-exchange, `__skip_amt` for pointer scaling, fetch add/sub, fetch and/or/xor, and `__cxx_atomic_is_lock_free`.

## Control Flow

Operations forward to `__atomic_store`, `__atomic_load`, `__atomic_exchange`, compare-exchange, and fetch builtins using addresses from `std::addressof`. Pointer fetch add/sub multiply the supplied delta by `sizeof(_Tp)` through `__skip_amt`, matching C++ pointer arithmetic instead of byte arithmetic.

## Dependencies

Depends on `__atomic/memory_order.h`, `__atomic/to_gcc_order.h`, configuration macros, `std::addressof`, and type traits for assignability and const removal. It requires compiler support for GCC-style atomic builtins.

## Integration Points

Selected by `support.h` when `_LIBCPP_HAS_GCC_ATOMIC_IMP` is available. This is the usual backend for libc++ on GCC/Clang-compatible compilers and feeds all public atomic specializations.

## Risks

Pointer delta scaling is an easy source of ABI-visible misbehavior. The header also carries incomplete array specializations for `__skip_amt`, volatile assignment fallbacks, and strict memory-order translation requirements for compare-exchange failure orders.

## Test/Build Signals

Build signals include compiling atomic headers with GCC atomic support and no C11 backend. Test signals include atomic pointer arithmetic, compare-exchange weak/strong behavior, lock-free reporting, volatile overloads, and every standard memory order.
