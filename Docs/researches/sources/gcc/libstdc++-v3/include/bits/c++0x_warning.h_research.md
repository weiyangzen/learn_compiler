# Research: sources/gcc/libstdc++-v3/include/bits/c++0x_warning.h

## Purpose
This header is a minimal language-mode guard. It exists to stop compilation early when a header or facility that requires C++11 support is included in a pre-C++11 translation unit.

## Important APIs/data structures
- Include guard `_CXX0X_WARNING_H`
- Single version check:
  - `#if __cplusplus < 201103L`
  - `#error This file requires compiler and library support for the ISO C++ 2011 standard...`

There are no runtime APIs, types, or data structures.

## Control flow
- Preprocessor-only flow:
  - if the file is included more than once, the include guard short-circuits further processing;
  - otherwise, if `__cplusplus` is less than `201103L`, preprocessing emits a fatal `#error`;
  - in compliant language modes the file contributes no declarations and simply ends.

## Dependencies
- None beyond the predefined `__cplusplus` macro.
- The file does not include any other headers and does not depend on library internals.

## Integration points
- The header comment names `iosfwd` as a public header that can pull this in.
- More generally, it serves as a lightweight gate that other libstdc++ headers can include when they want a standardized failure message instead of allowing deeper template errors in unsupported language modes.

## Risks
- The header is intentionally blunt: it produces an unconditional hard error rather than feature-by-feature degradation. That is correct for unsupported language modes, but it gives no fallback path.
- Its usefulness depends on consistent inclusion by higher-level headers. If a newer facility forgets to include this guard, users may see more confusing downstream errors instead.
- It is tied specifically to the C++11 threshold; newer feature gates must be handled elsewhere.

## Test/build signals
- The only signal is whether the translation unit is compiled with `-std=c++11` / `-std=gnu++11` or newer, as stated directly in the `#error` text.
- Because there is no code generation, this header affects build configuration only and has no runtime test surface.
