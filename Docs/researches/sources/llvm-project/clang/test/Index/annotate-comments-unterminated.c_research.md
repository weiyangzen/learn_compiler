# Research: sources/llvm-project/clang/test/Index/annotate-comments-unterminated.c

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/annotate-comments-unterminated.c`
Regression that properly terminated comments still attach to declarations even when followed later by an unterminated comment causing a compile error. Integration role is comment recovery amid lexer failure.
