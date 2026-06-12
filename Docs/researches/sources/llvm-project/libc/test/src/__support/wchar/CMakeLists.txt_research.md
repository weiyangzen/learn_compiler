# Research: sources/llvm-project/libc/test/src/__support/wchar/CMakeLists.txt

## Purpose
Registers libc support tests for UTF character conversion, stateful string conversion, and `wcsnrtombs`.

## Important APIs/Data Structures
Uses `add_custom_target` and `add_libc_test` for `utf8_to_32_test`, `utf32_to_8_test`, `string_converter_test`, and `wcsnrtombs_test`.

## Control Flow
Declares all four tests under `libc-support-tests`, despite creating `libc-support-wchar-tests` locally. Each test lists the support implementation targets it needs.

## Dependencies
Conversion tests depend on `character_converter`; string tests additionally depend on `string_converter`, `mbstate`, `error_or`, errno macros, and char type headers; `wcsnrtombs_test` also depends on the `wcsnrtombs` support target.

## Integration Points
Connects internal wchar conversion helpers to libc's common support test suite.

## Risks
The suite mismatch may be intentional or may leave `libc-support-wchar-tests` empty. Header type dependencies are important for `char8_t` and `char32_t` portability.

## Test/Build Signals
CMake configuration should produce four test targets with conversion and state dependencies resolved.
