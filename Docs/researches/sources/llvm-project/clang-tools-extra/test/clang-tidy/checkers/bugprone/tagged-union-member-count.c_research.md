# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count.c

## Purpose
This C fixture is core coverage for `bugprone-tagged-union-member-count`. It warns when a struct appears to pair an enum tag with a union that has more data members than tag values.

## Important APIs/Data Structures
The file defines `Tags3`, `Tags4`, `Union3`, `Union4`, several `struct maybeTaggedUnion*` no-warning cases, tagged-union structs using predefined and inline enums/unions, nested tagged unions, typedefed tags/unions, and a macro-generated tagged union. It also includes `<pthread.h>` from a test system include path to test system typedef suppression.

## Control Flow
There is no runtime behavior. The checker analyzes declarations and macro expansion locations. Expected warnings are attached to struct declarations and macro-generated records.

## Dependencies
The RUN line uses `%check_clang_tidy`, the checker, and `-isystem %S/Inputs/tagged-union-member-count/system`.

## Integration Points
It validates C record analysis, enum/union field pairing, ambiguity suppression, inline anonymous unions, nested records, typedef handling, macro locations, and ignoring system-header union typedefs.

## Risks
The heuristic can misidentify records with multiple possible tags or unions. System-header suppression is important to avoid warning on platform types such as `pthread_mutex_t`.

## Test/Build Signals
Passing means expected C tagged-union member-count warnings appear and ambiguous/system-header cases remain silent.
