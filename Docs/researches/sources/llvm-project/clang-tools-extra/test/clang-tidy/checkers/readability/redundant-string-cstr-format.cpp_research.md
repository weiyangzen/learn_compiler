# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-string-cstr-format.cpp

## Purpose
Tests `readability-redundant-string-cstr` for C++20 `std::format` and C++23-style print formatting APIs, where `std::string` can be passed directly instead of `c_str()`.

## Important APIs/Data Structures
Includes `<string>` and models/uses `std::format` and `std::print`-style calls through `TEST_STDFORMAT` and `TEST_STDPRINT` defines. The data is function argument matching for string parameters.

## Control Flow
Runs under C++20 and C++2b with different suffixes. Calls passing `s.c_str()` where the API accepts string-like arguments should warn and fix to `s`; unsupported or unsafe arguments remain unchanged.

## Dependencies
Depends on language mode, conditional compilation macros, string type recognition, and configured standard formatting API knowledge.

## Integration Points
Extends redundant-string-cstr coverage from ordinary functions into standard formatting facilities.

## Risks
Format APIs have overload sets and formatting semantics. Replacing `c_str()` in the wrong argument can select a different overload or change formatting behavior.

## Test/Build Signals
Passing requires 20 warnings and 12 fix checks across `STDFORMAT` and `STDPRINT` suffixes.
