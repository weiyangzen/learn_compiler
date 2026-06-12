# Research: sources/llvm-project/libcxx/include/__atomic/atomic_flag.h

## Purpose
Implements `std::atomic_flag`, including flag test, test-and-set, clear, C++20 wait/notify, and C-compatible helper functions.

## Important APIs/Data Structures
Defines `struct atomic_flag` with `__cxx_atomic_impl<_LIBCPP_ATOMIC_FLAG_TYPE> __a_`, member operations `test`, `test_and_set`, `clear`, `wait`, `notify_one`, `notify_all`, `__atomic_waitable_traits<atomic_flag>`, and free functions like `atomic_flag_test_and_set_explicit`.

## Control Flow
Member operations convert bool values to the platform flag type and call `__cxx_atomic_load`, `exchange`, or `store`. Wait delegates to `__atomic_wait` using the flag value, and notify delegates to atomic sync helpers. Free functions forward to member operations for volatile and non-volatile pointers.

## Dependencies
Depends on `atomic_sync`, waitable traits, memory order definitions, atomic support, config, and `addressof`.

## Integration Points
Used by `<atomic>` as the lock-free flag primitive and as a waitable type in C++20. Its waitable-traits specialization lets generic atomic wait code find the load operation and contention address.

## Risks
`clear` must only accept valid store orders, while `test`/wait require load-compatible orders. Layout and initialization (`ATOMIC_FLAG_INIT`) are ABI-sensitive. Volatile overloads must map to the correct support builtins.

## Test/Build Signals
Tests should cover initialization, deleted copy operations, volatile/non-volatile free functions, memory order diagnostics, wait/notify behavior, and lock-free expectations per platform.
