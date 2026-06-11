# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-crashes.c

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-crashes.c`
Purpose: crash regression for unsafe-buffer analysis on GNU statement-expressions in aggregate initializers. The only meaningful behavior is “no crash”; the visible expected diagnostic is unrelated (`excess elements in struct initializer`). Integration role is stability hardening for parser/analysis interaction on GNU extensions. Study note: it is a `.c` source under `SemaCXX` because the driver invocation is what matters, not path naming.
