# Research: sources/llvm-project/compiler-rt/lib/orc/bitmask_enum.h

## Purpose
This header lets ORC runtime enum types opt into type-preserving bitmask operators without repeated casts.

## Important APIs/Data Structures
Macros are `ORC_RT_MARK_AS_BITMASK_ENUM(LargestValue)` for intrusive enum marking and `ORC_RT_DECLARE_ENUM_AS_BITMASK(Enum, LargestValue)` for external specialization. Traits include `is_bitmask_enum`, `is_bitmask_enum_v`, and `largest_bitmask_enum_bit`. Helpers include `Mask<E>()` and `Underlying(E)`. Operators include `~`, `|`, `&`, `^`, and compound `|=`, `&=`, `^=`.

## Control Flow
Compile-time SFINAE enables operators only for marked enum types. `Mask` computes a mask from the largest bit using `bit_ceil`. `Underlying` casts enum values to the underlying type and asserts that values are non-negative and within the mask.

## Dependencies
The file depends on `stl_extras.h` for `bit_ceil`, plus `<cassert>` and `<type_traits>`.

## Integration Points
ORC runtime enum definitions can include `ORC_RT_MARK_AS_BITMASK_ENUM` or use `ORC_RT_DECLARE_ENUM_AS_BITMASK` in namespace `orc_rt`. Operators then return enum values rather than raw integral types.

## Risks
The largest-value parameter must be the largest individual bit, not an arbitrary combined mask. Negative enum values are unsupported. A typo in the assertion message says "langest", but behavior is unaffected. Incorrect marking can make `~` produce values outside intended semantic flags.

## Test/Build Signals
Compilation of enum bitwise expressions without casts validates SFINAE and operator availability. Runtime/debug signals include assertions for out-of-range enum values when assertions are enabled.
