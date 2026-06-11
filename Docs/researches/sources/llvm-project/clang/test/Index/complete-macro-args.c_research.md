# Research: sources/llvm-project/clang/test/Index/complete-macro-args.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-macro-args.c`
Purpose: member completion inside macro arguments, including nested macros, malformed invocations, variadics, and EOF edge cases. Key behavior: ordinary macro-argument positions still resolve `p->` context correctly, but unfinished variadic expansions at EOF degrade to `Unknown` completion context.
