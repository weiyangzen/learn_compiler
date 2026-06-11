# Research: sources/llvm-project/clang/test/Profile/func-entry.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/func-entry.c`
Purpose: checks `function_entry_count` metadata attachment from profile use. Important symbols are `foo`, `main`, and metadata nodes `[[FOO]]`/`[[MAIN]]` containing counts `1000` and `1`. Integration role: distinct from branch weights; this validates function-level entry summary propagation. Study note: uses `-disable-llvm-passes` to inspect raw frontend annotations.
