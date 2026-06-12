# Research: sources/llvm-project/libcxx/include/__atomic/is_always_lock_free.h

## Purpose
Defines an internal trait that asks the compiler whether an atomic object of a given type/size is always lock-free.

## Important APIs/Data Structures
Provides `__libcpp_is_always_lock_free<T>` with static boolean `__value`, implemented through `__atomic_always_lock_free(sizeof(T), nullptr)`.

## Control Flow
At compile time, the trait queries the compiler builtin for the type size with no specific runtime address and exposes the result as a constant.

## Dependencies
Depends on libc++ config and compiler atomic builtins.

## Integration Points
Used by `atomic.h` for `atomic<T>::is_always_lock_free` and by `aliases.h` to choose lock-free aliases.

## Risks
The null-address query may differ from alignment-sensitive runtime lock-free status for some contexts, which is why `atomic_ref` has its own aligned query. Compiler builtin availability and correctness are central.

## Test/Build Signals
Static assertion tests should compare expected lock-free values for fundamental types on supported targets and verify the trait is usable in constant expressions.
