# Research: sources/llvm-project/clang/test/CodeGen/kmsan-param-retval.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/kmsan-param-retval.c`
Purpose: tests KMSAN parameter metadata checks versus `noundef` analysis and eager-check settings. `bar(int x)` is simple, but the FileCheck logic distinguishes whether parameter shadow/origin loads remain under `-no-enable-noundef-analysis`, `-fno-sanitize-memory-param-retval`, or `-msan-eager-checks`. Dependencies are `-fsanitize=kernel-memory`, optimization, and KMSAN runtime conventions such as `__msan_get_context_state`. Integration role: protects frontend/IR contracts around when parameter-definedness can be assumed. Risk: the same source validates several policy modes, so reading the check prefixes is essential.
