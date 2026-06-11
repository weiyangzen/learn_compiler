# Research: sources/llvm-project/clang/test/CodeGen/function-attributes.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/function-attributes.c`
Purpose: broad attribute lowering test for ABI sign/zero extension, inline/noreturn/const/returns_twice/stackrealign, and call-site attribute propagation. Important symbols span `f0..f20`, `f9_t`, `f10_t`, `f17`, `setjmp`, `_setjmp`; checks validate both function definitions and call attributes. Dependencies are target ABI rules, C/C99 modes, and numerous source attributes. Integration role is core IR contract coverage; risks are wrong ABI extensions on small integers and missing special attrs on functions or indirect effects on calls.
