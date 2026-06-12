# Research: sources/llvm-project/libc/src/__support/macros/is_defined.h

## Purpose
Provides a constexpr-friendly macro test utility for checking whether another macro is defined.

## Important APIs/Data Structures
- `LLVM_LIBC_IS_DEFINED(macro)` compares stringified expanded and unexpanded macro forms.

## Control Flow
- If a macro is undefined, both stringifications produce its name; if defined, macro expansion changes the expanded string.
- The result is an expression using libc `cpp::string_view` comparison.

## Dependencies
- Depends on libc `CPP/string_view.h` and `macro-utils.h`.
- Uses `LLVM_LIBC_STRINGIFY` for the expansion-aware stringification side.

## Integration Points
- Useful for feature probes in constexpr contexts where `#ifdef` cannot appear inside normal expressions.
- Depends on `LIBC_NAMESPACE::cpp::string_view`, so namespace config must be established by included infrastructure.

## Risks
- This checks macro definition/expansion shape, not semantic truthiness; a macro defined as `0` still counts as defined.
- It may be less appropriate in pure preprocessor contexts than `#ifdef`.

## Test/Build Signals
- Compile tests should cover undefined macros, macros defined to `0`, `1`, and token strings.
- Constexpr usage tests should validate it can initialize `constexpr bool` values.
