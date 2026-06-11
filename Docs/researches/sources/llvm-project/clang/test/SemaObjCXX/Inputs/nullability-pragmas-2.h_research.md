# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-pragmas-2.h

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-pragmas-2.h`
Purpose: syntax/structure error test for malformed or misnested `#pragma clang assume_nonnull`. It checks invalid keyword `start`, illegal `#include` inside a pragma region, duplicate `begin`, and unterminated regions at EOF. Dependencies are only the included sibling header `nullability-pragmas-3.h`. Integration role: ensures pragma state tracking is file-scoped and emits structured notes to the opening pragma. Risk/study note: this file is about parser/state-machine correctness rather than type semantics.
