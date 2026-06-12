# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-starts-ends-with.cpp

## Purpose
This test validates `modernize-use-starts-ends-with`, replacing string prefix/suffix idioms with `starts_with` and `ends_with`.

## Important APIs/Data Structures
Fixtures include `std::string`, `std::string_view`, derived string classes, string-like structs with `starts_with` or `startsWith`, and many expressions using `find`, `rfind`, `compare`, `substr`, `strlen`, macros, negated comparisons, and operator rewrites.

## Control Flow
The check runs in C++20-or-later mode. It emits diagnostics and fixes for recognized idioms, converting equality/inequality comparisons into direct or negated `starts_with`/`ends_with` calls.

## Dependencies
It depends on `<string.h>`, `<string>`, C++20 string APIs, overload/member lookup, expression equivalence, and FileCheck.

## Integration Points
The file integrates matcher logic for string member calls, custom string-like types, inherited methods, macro tokens, and boolean expression rewriting.

## Risks
The check must preserve negation semantics, choose `startsWith` only when appropriate, avoid evaluating expressions twice, and avoid rewrites when length/position arguments do not match a prefix or suffix idiom.

## Test/Build Signals
Passing requires all expected replacements and no changes to negative cases where the compared position, length, or object relationship is unsafe.
