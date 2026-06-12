# Research: sources/linux/include/linux/overflow.h

## Purpose
Provides checked arithmetic, wrapping arithmetic, range-overflow tests, size calculation helpers, and flexible-array allocation/stack declaration macros.

## Important APIs/data structures
Important APIs/macros include `check_add_overflow`, `check_sub_overflow`, `check_mul_overflow`, `check_shl_overflow`, `wrapping_*`, `overflows_type`, range helpers, `size_mul`, `size_add`, `array_size`, `array3_size`, `struct_size`, `flex_array_size`, `DEFINE_FLEX`, and flex-counter helpers.

## Control flow
Callers compute arithmetic through compiler builtins or fallback expressions that store a result and return overflow status; allocation-size helpers compose checked sizes and saturate on overflow; flex helpers create correctly sized objects with count fields.

## Dependencies
Depends on compiler overflow builtins where available, type traits, `offsetof`, fortify/compile-time checks, and Linux size/type helper macros.

## Integration points
Integrates memory allocation, bounds checking, parser validation, and hardened integer arithmetic across the kernel.

## Risks
Result pointer types must match the intended arithmetic width. Ignoring the boolean overflow result or using raw arithmetic before checked helpers defeats the protection.

## Test/build signals
Build signals include compile-time type/check failures for invalid use. Runtime signals include graceful `SIZE_MAX`/overflow detection instead of undersized allocations or wrapped ranges.
