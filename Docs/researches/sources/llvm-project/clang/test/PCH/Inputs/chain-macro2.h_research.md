# Research: sources/llvm-project/clang/test/PCH/Inputs/chain-macro2.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/chain-macro2.h`
Purpose: companion fixture defining `BARFOO` as `void g(void);`. Dependencies/integration: same macro-chain coverage as above, but in a second AST layer. Risk/study note: paired with `chain-macro.c` to confirm both macros survive chaining.
