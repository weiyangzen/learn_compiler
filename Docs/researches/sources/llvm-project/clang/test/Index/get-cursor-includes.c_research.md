# Research: sources/llvm-project/clang/test/Index/get-cursor-includes.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/get-cursor-includes.c`
Minimal include-cursor test that includes the same header twice, then queries a cursor position inside an included header while forcing a PCH-backed include. The run lines combine `-write-pch`, `-include %t.h`, and `-cursor-at=...Inputs/get-cursor-includes-2.h:1:5`; the expected result is an `inclusion directive=get-cursor-includes-1.h`. Dependencies are external `Inputs` headers and preprocessing records; the risk is entirely location/provenance sensitive rather than AST-complex.
