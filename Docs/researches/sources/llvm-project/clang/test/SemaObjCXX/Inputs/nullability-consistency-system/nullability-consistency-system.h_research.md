# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-system/nullability-consistency-system.h

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-system/nullability-consistency-system.h`
Purpose: reproduces/null-tests nullability consistency diagnostics in a header intended to be treated as a system header. `WARN_IN_SYSTEM_HEADERS` gates whether `system1(int *ptr)` should warn, while `system2(int * _Nonnull)` is the control case. Integration role: isolates system-header suppression/enablement logic for nullability warnings. Risk/study note: the comment indicates a prior bug was not triggered by `#pragma clang system_header` alone, so consumers likely manipulate inclusion context externally.
