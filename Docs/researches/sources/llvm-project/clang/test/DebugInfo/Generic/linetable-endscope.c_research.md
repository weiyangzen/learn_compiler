# Research: sources/llvm-project/clang/test/DebugInfo/Generic/linetable-endscope.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/linetable-endscope.c`
Purpose: checks return instructions at function end are assigned to the lexical-scope closing brace when appropriate. Key symbol is `foo(char c)` and the checked store vs `ret` locations. Integration is `FinishFunction()` end-scope logic; risk is debugger stepping at function epilogues.
