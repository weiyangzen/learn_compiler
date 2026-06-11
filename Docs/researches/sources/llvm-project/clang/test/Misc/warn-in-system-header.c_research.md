# Research: sources/llvm-project/clang/test/Misc/warn-in-system-header.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/warn-in-system-header.c`
Verifies `-verify` can still expect a warning originating in a system header included via `-isystem`. Depends on companion header with `#warning`. Risk/study: source locations must resolve to the header, not caller.
