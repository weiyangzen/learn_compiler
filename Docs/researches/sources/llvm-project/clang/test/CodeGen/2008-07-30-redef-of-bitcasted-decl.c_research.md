# Research: sources/llvm-project/clang/test/CodeGen/2008-07-30-redef-of-bitcasted-decl.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-07-30-redef-of-bitcasted-decl.c`
Purpose: regression for tentative array definition later completed with a real definition without leaving dangling bitcast mappings. Important symbols are tentative `char s[];`, definition `char s[5] = "hi";`, `bar`, and `foo`; integration is global declaration replacement.
