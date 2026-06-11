# Research: sources/llvm-project/clang/test/Index/Inputs/preamble-with-implicit-import.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/preamble-with-implicit-import.h`
Includes only `A.h` but declares `useTypeFromB(Typo *)`, referencing a type defined in `B.h` that is not imported. This intentionally creates an implicit-import/preamble visibility problem.
