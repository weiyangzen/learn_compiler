# Research: sources/llvm-project/libcxx/include/__atomic/atomic.h

## Purpose
Implements `std::atomic<T>`, its integral, pointer, and C++20 floating-point specializations, plus the C-style free function API for atomic operations.

## Important APIs/Data Structures
Key structures are `__atomic_base<T, is_integral_non_bool>`, `atomic<T>`, `atomic<T*>`, C++20 `atomic<floating_point>`, `__atomic_waitable_traits` specializations, and free functions such as `atomic_store`, `atomic_load`, compare-exchange, wait/notify, and fetch operations. It stores values in `__cxx_atomic_impl<T>` and exposes `value_type`, `difference_type`, and `is_always_lock_free`.

## Control Flow
Member functions validate memory orders through macros, then delegate to `__cxx_atomic_*` support builtins. Integral specializations add fetch arithmetic/bitwise operations and operators. Pointer specialization adds scaled pointer arithmetic and rejects function pointers. Floating-point specialization uses native RMW builtins when available or a compare-exchange loop fallback. Free functions forward to the corresponding member functions.

## Dependencies
Depends on atomic sync/wait traits, memory-order checks, floating-point RMW helpers, lock-free traits, atomic support builtins, addressof, type traits, forwarding, ptrdiff, and `cstring`.

## Integration Points
This is the core implementation behind `<atomic>`, aliases, `atomic_flag`-adjacent wait support, and C++20 wait/notify. It defines the waitable-traits bridge used by `atomic_sync.h`.

## Risks
Memory order validation, volatile overload availability, and ABI/layout of `atomic<T>` are high risk. Floating-point compare-exchange loops must handle platforms without native RMW and long-double compiler quirks. Pointer arithmetic scaling and function-pointer rejection must remain correct.

## Test/Build Signals
Tests should cover all free/member operations, valid/invalid memory orders, lock-free traits, volatile overload constraints, wait/notify, floating-point fetch operations, pointer arithmetic, and compile-only mandates for trivially copyable types.
