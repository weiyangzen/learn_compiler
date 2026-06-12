# Research: sources/llvm-project/libcxx/include/__format/formatter_pointer.h

## Purpose
This header implements formatter specializations for `nullptr_t`, `void*`, and `const void*`. It formats pointer values as hexadecimal integers with pointer-specific parsing rules.

## Important APIs/Data Structures
- `__formatter_pointer<CharT>` stores a pointer-field parser.
- `parse` validates pointer display type with `__process_display_type_pointer`.
- `format(const void*, Context&)` converts the pointer to `uintptr_t`, forces alternate form, maps pointer case to hexadecimal type, and delegates to integer formatting.
- Specializations cover `formatter<nullptr_t, CharT>`, `formatter<void*, CharT>`, and `formatter<const void*, CharT>`.
- C++23 nonlocking optimization flags are enabled for the supported pointer types.

## Control Flow
Parsing accepts only pointer-compatible fields. Formatting materializes specs, forces a `0x`/`0X` prefix, rewrites the presentation to lower- or upper-case hexadecimal, and calls `__format_integer` on the numeric pointer representation.

## Dependencies
The header depends on `nullptr_t`, format concepts, parse context, the primary formatter, shared integral/output helpers, parser specs, and `uintptr_t`.

## Integration Points
`format_arg_store` classifies `void*`, `const void*`, and `nullptr_t` as pointer arguments. The shared integer implementation handles all padding, sign-neutral numeric output, and hexadecimal digit casing.

## Risks
`reinterpret_cast<uintptr_t>` assumes the implementation's pointer-to-integer representation is usable for formatting. Only void pointer categories are supported by the standard specialization; typed pointers should not become accidentally formattable. Prefix and uppercase behavior must track standard pointer presentation rules.

## Test/Build Signals
Tests should cover null pointers, non-null `void*` and `const void*`, lower and upper pointer presentations, width/alignment/zero-padding interactions, rejection of invalid pointer specs, and C++23 nonlocking flags.
