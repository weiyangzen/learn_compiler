# Research: sources/llvm-project/clang/test/Preprocessor/utf8-allowed-chars.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/utf8-allowed-chars.c`
Purpose: mirrors the UCN identifier-allowance test but with literal UTF-8 source characters. It checks allowed continuation and initial characters across C99/C11 and C++03/C++11, plus diagnostics for disallowed characters and decomposed combining marks. Integration role is lexer acceptance of UTF-8 identifiers rather than escaped UCNs. Risk is encoding-sensitive, but the file explicitly depends on preserved Unicode content.
