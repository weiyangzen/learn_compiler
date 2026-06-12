# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/PrintASTTests.cpp

## Purpose
This file tests `printTemplateSpecializationArgs()` for several template specialization forms. It ensures clangd prints user-facing template arguments consistently for classes, functions, variable templates, template template parameters, parameter packs, and partial specializations.

## Important APIs/Data Structures
- `printTemplateSpecializationArgs(const NamedDecl&)` is the AST utility under test.
- `Case` stores annotated code and expected printed argument strings.
- Parameterized fixture `ASTUtils` runs the same visitor-based assertion across cases.
- Local `RecursiveASTVisitor` visits `NamedDecl`s and records printed template args at annotated points.
- `Annotations`, `TestTU`, and `sourceLocToPosition()` connect source markers with AST declarations.

## Control Flow
Each parameterized case builds a `TestTU` from annotated code, traverses the translation unit declarations, and when a visited `NamedDecl` location matches the next annotation point, records `printTemplateSpecializationArgs()`. The recorded sequence is compared against the case's expected strings.

## Dependencies
The file depends on clangd `AST`, `Annotations`, `Protocol`, `SourceCode`, and `TestTU` helpers, Clang `RecursiveASTVisitor`, and gtest/gmock.

## Integration Points
Printed specialization arguments are used by clangd UI features and test matchers that need stable names for specialized declarations. This suite protects formatting for cases also observed in `ParsedASTTests.cpp`.

## Risks
- Visitor order and source-location matching must remain aligned with annotation order.
- Expected strings depend on Clang printing policy details such as spacing in `T *`.
- The suite covers representative forms, not every possible non-type/template argument.

## Test/Build Signals
Passing parameterized tests indicate clangd's AST printing utility continues to produce stable template argument strings for common specialization patterns.
