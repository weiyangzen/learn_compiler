# Research: sources/llvm-project/libc/src/__support/wchar/CMakeLists.txt

## Purpose
Defines build targets for internal multibyte and wide-character conversion helpers.

## Important APIs/Data Structures
Targets include `mbstate`, `string_converter`, `character_converter`, `wcrtomb`, `mbrtowc`, `mbsnrtowcs`, and `wcsnrtombs`.

## Control Flow
The file registers foundational state/converter headers first, then builds individual conversion headers and the `mbrtowc` object library with their dependencies.

## Dependencies
Depends on char/wchar/size type headers, errno macros, common/error support, null-check macros, assertions, math extras, and local converter targets.

## Integration Points
Used by public wide-character and multibyte conversion functions.

## Risks
Dependency ordering matters because string conversion depends on character conversion and state. `mbrtowc` is an object target while several others are header-only.

## Test/Build Signals
Builds should verify all targets compose. Runtime tests should cover UTF-8 to wchar and wchar to UTF-8 conversions through public APIs.
