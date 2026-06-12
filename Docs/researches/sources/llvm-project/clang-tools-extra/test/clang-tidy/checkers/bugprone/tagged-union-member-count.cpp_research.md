# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count.cpp

## Purpose
This C++ fixture tests `bugprone-tagged-union-member-count` with C++ records, scoped enums, typed enums, namespaces, classes, structs, anonymous unions, and nested tagged-union declarations.

## Important APIs/Data Structures
It defines `Tags3`, `Tags4`, `Classtags3`, `Typedtags3`, `Union3`, `Union4`, ambiguous `MaybeTaggedUnion*` classes, many `TaggedUnion*` class/struct forms, and namespaced `testnamespace::Tags3`/`Union4`.

## Control Flow
The file is declaration-only for checker purposes. Warnings are expected when a single enum tag with three values is paired with a union containing four members. Ambiguous multiple-tag or multiple-union records are no-warning cases.

## Dependencies
The RUN line uses C++98-or-later, `%check_clang_tidy`, `-I%S/Inputs/tagged-union-member-count`, and a system include path.

## Integration Points
It validates C++ class/struct matching, scoped enum support, fixed underlying enum types, typedefs, anonymous unions, nested classes, namespaces, and user/system include interactions.

## Risks
Candidate-pairing heuristics can over-warn when records contain several enum or union fields. Scoped enum and namespace qualification must be handled consistently.

## Test/Build Signals
Passing means all expected "more data members than tags" diagnostics match across C++ language forms while ambiguous cases stay quiet.
