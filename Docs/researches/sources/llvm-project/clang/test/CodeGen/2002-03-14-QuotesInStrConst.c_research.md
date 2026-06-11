# Research: sources/llvm-project/clang/test/CodeGen/2002-03-14-QuotesInStrConst.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-03-14-QuotesInStrConst.c`
Purpose: checks quotes are escaped correctly in emitted string constants. Key return string is `"*** Word \"%s\" on line %d is not"`; integration is compile-only; risk is IR syntax breakage from unescaped quotes.
