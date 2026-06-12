# Research: sources/llvm-project/libcxx/include/__type_traits/make_signed.h

## Purpose
Implements `std::make_signed` and its libc++ internal alias for integral and enumeration types.

## Important APIs/Data Structures
`__make_signed<T>`, `__make_signed_t<T>`, public `make_signed<T>`, and `make_signed_t<T>` map integer/enumeration types to a signed type of matching size while preserving cv qualifiers through `__copy_cv_t`.

## Control Flow
The primary template is enabled for integral or enum types, chooses a candidate from a size-ordered `__type_list`, and then applies explicit specializations for standard integer and 128-bit types. `bool` intentionally has no result.

## Dependencies
Depends on `copy_cv`, `is_enum`, `is_integral`, `remove_cv`, and `type_list`.

## Integration Points
Feeds public `<type_traits>` and internal code needing signed counterparts, including comparison and numeric helpers.

## Risks
Enum handling relies on size-based selection, so unusual ABI widths must match the type list assumptions. `bool` and non-integral inputs must remain ill-formed as required.

## Test/Build Signals
Static assertions should cover all standard integer widths, cv preservation, enums, optional `__int128_t`, and negative tests for `bool`/non-integral inputs.
