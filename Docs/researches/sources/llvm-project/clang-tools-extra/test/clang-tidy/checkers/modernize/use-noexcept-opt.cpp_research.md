# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-noexcept-opt.cpp

## Purpose
This test covers `modernize-use-noexcept` when the check is configured to remove non-empty dynamic exception specifications instead of translating them to `noexcept(false)`.

## Important APIs/Data Structures
The file includes declarations with `throw()`, `throw(A, B)`, function-pointer exception specs, macro-spelled `THROW`, nested function types, defaulted constructors, delete operators, destructors, member function pointers, typedefs, and a deliberately malformed area.

## Control Flow
The harness runs with options that change replacement policy. `CHECK-MESSAGES` validates diagnostics; `CHECK-FIXES` confirms empty specs become `noexcept` while non-empty specs are stripped, often leaving surrounding spacing intact.

## Dependencies
It depends on C++ exception specification AST nodes, macro spelling, pointer-to-function syntax, and clang-tidy fix-it generation.

## Integration Points
The file integrates the check with complex declarator rewriting, macro-expanded `throw`, default arguments containing `throw` expressions, and class special members.

## Risks
Removing tokens from nested declarators can easily produce invalid syntax. The test also guards against crashes in template/operator-new contexts and against touching real `throw` expressions in default arguments.

## Test/Build Signals
Passing requires the configured removal behavior, `noexcept` for empty specs, correct edits in nested declarators, and no crash on the trailing malformed construct.
