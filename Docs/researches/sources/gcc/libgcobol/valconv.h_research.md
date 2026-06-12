# Research: sources/gcc/libgcobol/valconv.h

## Purpose
`valconv.h` defines the public conversion/editing interface for the value-conversion subsystem and exposes the custom alphabet state container used elsewhere in `libgcobol`.

## Important APIs/data structures
- `struct alphabet_state` contains:
  - `unsigned short collation[256]`
  - `unsigned char low_char`
  - `unsigned char high_char`
- Global:
  - `extern std::unordered_map<size_t, alphabet_state> __gg__alphabet_states`
- Exported `extern "C"` functions:
  - `__gg__realloc_if_necessary`
  - `__gg__alphabet_create`
  - `__gg__string_to_numeric_edited`
  - `__gg__string_to_alpha_edited`
  - `__gg__currency_sign_init`
  - `__gg__currency_sign`
  - `__gg__remove_trailing_zeroes`

## Control flow
This header only declares interfaces. Consumers use it to create alphabet metadata, format edited strings, and manage currency-sign configuration.

## Dependencies
- Requires `std::unordered_map`, `size_t`, and `cbl_encoding_t` to be available through prior includes or translation-unit context.
- Couples directly to `valconv.cc`.

## Integration points
- Shared between the runtime library and the COBOL frontend, per the implementation comment in `valconv.cc`.
- Part of the broader conversion subsystem alongside `stringbin.h` and `libgcobol.h`.

## Risks
- Because this file is shared across multiple build contexts, missing includes or different transitive include orders could break compilation.
- Exposing mutable global state increases the chance of hidden coupling across runtime modules.

## Test/build signals
- Header consumers compiling in both frontend and runtime contexts are an important build signal.
- Behavioral tests belong mostly to `valconv.cc`, but link/ABI checks should ensure the declared C interfaces remain stable.
