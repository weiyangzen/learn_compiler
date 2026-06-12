# Research: sources/llvm-project/libc/src/__support/math_extras.h

## Purpose
provides constexpr integer bit-mask, overflow, carry/borrow, and bit-position helpers modeled after LLVM `MathExtras` for libc support code.

## Important APIs/Data Structures
Important templates include `mask_trailing_ones`, `mask_leading_ones`, `mask_trailing_zeros`, `mask_leading_zeros`, `add_overflow`, `sub_overflow`, `mul_overflow`, `add_with_carry`, `sub_with_borrow`, `first_leading_zero`, `first_leading_one`, `first_trailing_zero`, `first_trailing_one`, and `count_zeros`.

- Includes: `"src/__support/CPP/bit.h"`, `"src/__support/CPP/limits.h"`, `"src/__support/CPP/type_traits.h"`, `"src/__support/macros/attributes.h"`, `"src/__support/macros/config.h"`.
- Visible symbols detected in this file: `mask_trailing_ones`, `T_BITS`, `mask_leading_ones`, `mask_trailing_zeros`, `mask_leading_zeros`, `add_overflow`, `sub_overflow`, `mul_overflow`, `add_with_carry`, `sub_with_borrow`, `first_leading_zero`, `first_leading_one`.

## Control Flow
Most functions are constexpr templates constrained to unsigned types where appropriate. Overflow helpers prefer compiler builtins and fall back to arithmetic checks; carry/borrow helpers prefer type-specific builtins outside constant evaluation and otherwise compose overflow checks.

## Dependencies
It depends on libc's `cpp::bit`, `cpp::limits`, `cpp::type_traits`, macro attributes/config headers, and compiler builtin availability.

## Integration Points
These helpers are shared infrastructure for low-level numeric code, including safe memory sizing and multiword arithmetic paths that need portable constexpr fallbacks.

## Risks
Risks include signed fallback overflow assumptions in `mul_overflow`, compiler-builtin availability differences, and misuse with non-unsigned types where templates intentionally SFINAE out.

## Test/Build Signals
Signals include constexpr compile tests, unsigned boundary tests for masks and first-bit helpers, builtin and non-builtin builds, and sanitizer coverage for overflow fallbacks.
