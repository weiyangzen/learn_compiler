# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-string-cstr.cpp

## Purpose
Main suite for `readability-redundant-string-cstr`, detecting `c_str()` or `data()` calls on strings where the string object is already accepted.

## Important APIs/Data Structures
Includes `<string>` and uses string variables, function calls, constructors, overloaded operators, templates, and contexts where raw C strings are or are not required.

## Control Flow
Positive cases expect accessor removal and direct string use. Negative cases preserve accessor calls for raw pointer APIs, ambiguous overloads, null-termination needs, or non-string types.

## Dependencies
Depends on standard string declarations, overload resolution, string type recognition, and fix-it replacement of member calls.

## Integration Points
Central regression fixture for redundant string accessor cleanup, supported by format/function/MSVC companion files.

## Risks
`c_str()` can be semantically required for C APIs or overload selection. Removing it blindly can call different overloads or change lifetime expectations.

## Test/Build Signals
Passing requires 35 diagnostics and 37 fix checks.
