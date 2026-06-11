# Research: sources/llvm-project/clang/test/Index/record-parsing-invocation.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/record-parsing-invocation.c`
Purpose: verify analogous structured invocation recording for parse operations, including cleanup of the emitted file on successful parse and inclusion of unsaved-file hashes for remapped sources. The source deliberately crashes the parser unless `AVOID_CRASH` is defined.

Important symbols/configuration: `#pragma clang __debug parser_crash`, `CINDEXTEST_INVOCATION_EMISSION_PATH`, crash/no-crash runs, and remapped unsaved-file run checked via JSON. Dependencies are libclang parse invocation logging, crash recovery, and file cleanup behavior. Risk is test-environment dependence around temporary files and parser-crash support.

Study notes: this file distinguishes failed parse persistence from successful parse cleanup, which is more than simple logging correctness.
