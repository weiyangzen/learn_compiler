# Research: sources/llvm-project/clang/test/Index/Inputs/preamble-with-implicit-import-B.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/preamble-with-implicit-import-B.h`
Header with `#pragma once`, circular include to `C.h`, and `typedef struct { char x; } Typo;`. It is the source of `Typo` in an implicit import/circular include scenario.
