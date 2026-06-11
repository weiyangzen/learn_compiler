# Research: sources/llvm-project/clang/test/PCH/Inputs/gch-probe.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/gch-probe.h`
Purpose: minimal header used to test GCC-style `.gch` probing behavior. Important symbol is `void g(void);`. Dependencies/integration: frontend header search / PCH probing rather than AST content. Risk/study note: content is irrelevant; file existence and format detection are what matter.
