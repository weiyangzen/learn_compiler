# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-string-cstr-function.cpp

## Purpose
Tests `readability-redundant-string-cstr` with configured `StringParameterFunctions`, covering user-specified functions that accept strings directly.

## Important APIs/Data Structures
Includes `<string>` and defines/customizes functions such as `fmt::format`, `fmt::print`, `BaseLogger::operator()`, and `BaseLogger::Log` through check configuration.

## Control Flow
The check should diagnose `c_str()` arguments passed to configured functions and produce fixes that pass the string object directly. Nonconfigured or unsafe calls remain silent.

## Dependencies
Depends on clang-tidy option parsing for semicolon-separated function names, name lookup, member operator matching, and string type recognition.

## Integration Points
Validates user-extensible integration points for redundant-string-cstr beyond hardcoded standard APIs.

## Risks
Function-name matching can be too broad or too narrow, especially for overloads, namespaces, and member functions. Incorrect matches can change overload resolution.

## Test/Build Signals
Passing requires 18 diagnostic checks and 10 fix checks.
