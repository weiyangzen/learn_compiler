# Research: sources/llvm-project/clang/test/Lexer/ms-compatibility.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/ms-compatibility.c`
- Purpose/integration: preprocessor test for MS compatibility affecting adjacent wide-string token formation through macro expansion (`L#x` versus `L "aaa"` behavior).
- Risks/study notes: subtle because it targets token spacing/concatenation semantics, not type checking; useful for studying Microsoft-specific preprocessing compatibility.
