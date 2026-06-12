# Research: sources/llvm-project/libcxx/include/__atomic/aliases.h

## Purpose
Defines the standard atomic typedef aliases for fundamental, character, fixed-width, pointer-sized, and C++20 lock-free integral atomic types.

## Important APIs/Data Structures
Aliases include `atomic_bool`, character and integer atomic names, fixed-width `atomic_int*_t`/`atomic_uint*_t`, pointer-sized aliases, and C++20 `atomic_signed_lock_free`/`atomic_unsigned_lock_free`. Internal helpers choose `__largest_lock_free_type` and `__contention_t_or_largest`.

## Control Flow
Most aliases map directly to `atomic<T>`. For lock-free aliases, preprocessor checks and `__libcpp_is_always_lock_free` select the largest always-lock-free integral type, preferring the contention type when appropriate, then wrap it in `atomic` and unsigned conversion for the unsigned alias.

## Dependencies
Depends on `atomic.h`, `atomic_lock_free.h`, `contention_t.h`, lock-free trait helpers, size/ptrdiff headers, conditional and make_unsigned traits, and `<cstdint>`.

## Integration Points
Included by `<atomic>` to expose standard names and to align wait/notify contention type choices with platform lock-free capabilities.

## Risks
Platform-dependent lock-free selection can change ABI-relevant alias types. Character type availability (`char8_t`, wide characters) must follow standard mode/configuration. Fixed-width aliases require corresponding `<cstdint>` types.

## Test/Build Signals
Build tests should cover all standard modes, platforms with different lock-free widths, char8_t availability, and type trait assertions for each alias.
