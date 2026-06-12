# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/is_always_lock_free.h

## Purpose
`is_always_lock_free.h` provides libc++'s compile-time query for whether an atomic storage size is always lock-free.

## Important APIs/Data Structures
The central template is `__libcpp_is_always_lock_free<T>`, whose static `__value` member calls `__atomic_always_lock_free(sizeof(T), nullptr)`.

## Control Flow
There is no runtime flow. Template instantiation asks the compiler builtin whether objects of the instantiated type's size are always lock-free.

## Dependencies
It depends on libc++ config and the compiler `__atomic_always_lock_free` builtin.

## Integration Points
The trait is used by atomic classes and aliases to expose `is_always_lock_free`-style compile-time information in standard atomics.

## Risks
The result is target/compiler-specific and only covers sizes the compiler reports. It must stay consistent with public lock-free macros and the backend's `__cxx_atomic_is_lock_free` behavior.

## Test/Build Signals
Build validation is instantiating the trait for standard atomic storage sizes. Tests should compare trait values against expected compiler macros for the target.
