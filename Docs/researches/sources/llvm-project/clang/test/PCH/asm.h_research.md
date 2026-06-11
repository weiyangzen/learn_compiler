# Research: sources/llvm-project/clang/test/PCH/asm.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/asm.h`
Purpose: inline-asm fixture covering operand constraints, symbolic names, `asm volatile goto`, labels, and clobber spellings. Important symbols are `f()` and `clobbers()`. Dependencies/integration: GNU asm AST serialization, x86 register/clobber parsing. Risk/study note: clobber spellings like `"ax"`, `"%ax"`, and `"#ax"` are intentionally varied to stress normalization.
