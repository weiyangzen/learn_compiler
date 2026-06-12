# Research: sources/linux/tools/include/linux/overflow.h

## Purpose
Provides overflow-checked arithmetic and saturating size calculation helpers.

## Important APIs/data structures
`is_signed_type`, `type_min`, `type_max`, `check_add_overflow`, `check_sub_overflow`, `check_mul_overflow`, `size_mul`, `array_size`, `array3_size`, `__ab_c_size`, and `struct_size`.

## Control flow
Check macros enforce matching operand/result pointer types, then call compiler overflow builtins. Size helpers return `SIZE_MAX` on detected overflow. `struct_size` combines trailing-array element sizing with base structure size.

## Dependencies
Includes `linux/compiler.h`; relies on `SIZE_MAX`, `size_t`, and `__must_be_array` through the broader include environment.

## Integration points
Used by allocation sizing and bit/mask validation helpers to avoid arithmetic wraparound.

## Risks
The macros intentionally reject mixed operand types even though compiler builtins may allow them. `_Bool` is called out as not a meaningful arithmetic target.

## Test/build signals
Unit tests should cover no-overflow, boundary-overflow, signed/unsigned types, and struct trailing-array sizing.
