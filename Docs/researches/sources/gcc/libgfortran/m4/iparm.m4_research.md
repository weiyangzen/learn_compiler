# Research: sources/gcc/libgfortran/m4/iparm.m4

## Purpose
- Centralizes filename-driven type and symbol-name derivation for libgfortran’s generated intrinsic sources.

## Important APIs/Data Structures
- Defines helper macros such as `get_typename`, `get_arraytype`, `define_type`, `name`, `u_name`, `rtype_ccode`, `atype_max`, `atype_min`, `atype_inf`, `atype_nan`, `initval`, and `back_arg`.
- Parses the current `file` name to infer source type, result type, intrinsic name, and optional return-kind suffixes.
- Encodes both signed and unsigned integer families, including the `m` and `s` filename letter cases mapped to `GFC_UINTEGER_*`.

## Control Flow
- `define_type` branches on whether the type token begins with a digit, allowing shorthand integer-kind filenames.
- Subsequent macros derive result-type qualifiers, numeric limits, uppercase intrinsic names, and whether a `back` argument should appear in emitted signatures.
- No runtime control flow exists; everything executes during m4 expansion.

## Dependencies
- Depends on GNU m4 string/regex primitives and on the repository’s filename conventions for generated sources.
- Other m4 templates in this directory assume these macros are included first.

## Integration Points
- This is the core metadata layer for most generated libgfortran intrinsic templates, including `ifunction*`, `iforeach*`, `pow*`, `matmul*`, and packing helpers.
- `regenerate.sh` indirectly relies on it whenever a source template includes `iparm.m4`.

## Risks
- The approach is highly convention-driven; renaming templates or generated targets can silently change emitted types and symbol names.
- Numeric-limit helpers such as `atype_min` embed special cases for unsigned and integer families that are easy to break during extension work.
- Because many templates reserve names derived here, macro collisions can be difficult to debug.

## Test/Build Signals
- Successful regeneration of a wide range of generated files is the main build signal for this metadata layer.
- Any failure usually appears as malformed symbol names, missing prototypes, or incorrect type guards during C compilation of generated outputs.
