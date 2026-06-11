# Research: sources/llvm-project/clang/test/Index/comment-lots-of-unknown-commands.c

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/comment-lots-of-unknown-commands.c`
Stress test for comment parsing with many unknown `@command` names, designed to exceed earlier command-ID encoding limits without wrapping. Integration role is parser robustness and AST preservation for large unknown-command vocabularies.
