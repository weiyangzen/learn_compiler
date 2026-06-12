# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-format-member.cpp

## Purpose
This test validates `modernize-use-std-format` for member format-like functions.

## Important APIs/Data Structures
`MyClass::StrFormat` is a templated member function. Calls use dot, pointer arrow, dereferenced pointer, and a derived class.

## Control Flow
The check is configured with `StrFormatLikeFunctions: 'MyClass::StrFormat'` and replacement member name `format`. It rewrites each member call in place.

## Dependencies
It depends on member-call matching, inheritance-aware lookup, format-string conversion, and preservation of object expressions.

## Integration Points
The file covers the member-function path of the format modernization check, distinct from free functions.

## Risks
The fixer must preserve receiver syntax (`.`, `->`, `(*p).`) and not accidentally qualify the replacement as a free function.

## Test/Build Signals
Passing requires fixes to `myclass.format`, `pmyclass->format`, `(*pmyclass).format`, and `derived.format`.
