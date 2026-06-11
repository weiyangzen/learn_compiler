# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/Methods.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/Methods.h`
- Purpose: C++ method/operator fixture with nested classes and linkage blocks.
- Important symbols: `IntWrapper` methods/operators, `IntWrapper2`, `IntWrapper3`, nested `Outer::Inner`.
- Dependencies/integration: used by `methods.cpp` to validate APINotes targeting of methods, operators, nested methods, and mixed linkage namespaces.
- Risks/study notes: operator methods are explicit edge cases in the test expectations.
