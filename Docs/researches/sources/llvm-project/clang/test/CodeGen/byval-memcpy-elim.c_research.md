# Research: sources/llvm-project/clang/test/CodeGen/byval-memcpy-elim.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/byval-memcpy-elim.c`
Purpose: verifies Clang avoids unnecessary memcpy materialization for by-value calls when source alignment is sufficient, but still emits memcpy when stronger byval alignment is required. Important symbols/configuration: `Test1S`, `Test2S`, `Test3S`, call sites `test1`, `test2`, `test3`. Dependencies/integration: targets ABI-lowering decisions for byval arguments on x86_64 Darwin and checks interaction between lvalue loads, local copies, and alignment guarantees. Risks/study notes: the core concept is that byval lowering is alignment-sensitive; the file is good for studying when front-end/ABI codegen must synthesize an aligned temporary.
