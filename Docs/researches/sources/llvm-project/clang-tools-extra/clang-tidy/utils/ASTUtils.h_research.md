# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/ASTUtils.h

## Purpose
Declares common AST helper functions for clang-tidy utilities and checks.

## Important APIs/Data Structures
The header declares helpers for function ancestry, binary/ternary expression detection, macro flag spelling, macro range classification, fix-it eligibility, statement identity, and anonymous-record indirect-field lookup.

## Control Flow
There is no executable control flow in the header. It defines the contracts consumed by implementation files and checks.

## Dependencies
Includes `clang/AST/AST.h`, exposing Clang declaration, statement, expression, source, and type classes to callers.

## Integration Points
Included by utility implementations and checks such as `UseStdMinMaxCheck.cpp`. It forms part of the shared `clangTidyUtils` API surface.

## Risks
The API exposes raw Clang AST pointers and assumes callers provide valid contexts/source managers. The `rangeCanBeFixed` comment notes a known false negative for fully macro-expanded ranges.

## Test/Build Signals
Header consistency is validated by compiling `clangTidyUtils` and downstream checks. Runtime behavior is tested indirectly through checks that exercise the declared helpers.
