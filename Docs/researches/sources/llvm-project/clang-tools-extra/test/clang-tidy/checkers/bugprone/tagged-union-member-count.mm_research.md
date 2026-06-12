# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count.mm

## Purpose
This Objective-C++ fixture verifies that `bugprone-tagged-union-member-count` works in `.mm` translation units while covering the same C++ tagged-union shapes.

## Important APIs/Data Structures
The file defines `Tags3`, `Tags4`, scoped and typed enums, `Union3`, `Union4`, ambiguous `MaybeTaggedUnion*` classes, tagged-union classes/structs, anonymous unions, nested tagged unions, and namespaced tag/union pairs.

## Control Flow
There is no runtime flow. The checker analyzes declarations in Objective-C++ mode and emits warnings for records with four union members but only three tag values.

## Dependencies
The RUN line invokes `%check_clang_tidy` with the tagged-union system include path. The `.mm` extension selects Objective-C++ parsing.

## Integration Points
It validates that the checker is language-mode agnostic for C++ record constructs and remains stable under Objective-C++ frontend mode.

## Risks
Objective-C++ parsing can change AST node contexts or source locations. The checker must not assume pure C++ translation units.

## Test/Build Signals
Passing means expected tagged-union diagnostics match in `.mm` mode and ambiguous cases remain no-warning.
