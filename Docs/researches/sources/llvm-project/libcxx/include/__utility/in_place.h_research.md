# Research: sources/llvm-project/libcxx/include/__utility/in_place.h

## Purpose
Defines in-place construction tag types and detection helpers.

## Important APIs/Data Structures
`in_place_t`, `in_place`, `in_place_type_t<T>`, `in_place_type<T>`, `in_place_index_t<I>`, `in_place_index<I>`, and internal `__is_inplace_type`/`__is_inplace_index`.

## Control Flow
Tags are empty explicit-constructor types. Detection helpers strip cvref and match specializations for type and index tags.

## Dependencies
Uses `size_t`, `integral_constant`, `remove_cvref`, and `__config`.

## Integration Points
Used by optional, variant, expected, pair-like construction, and public `<utility>` in C++17 and newer.

## Risks
Tags must remain unambiguous and explicit to prevent accidental overload selection. Detection must strip cvref consistently.

## Test/Build Signals
Compile tests should cover tag construction, variable templates, overload resolution, detection helpers, and C++17 visibility.
