# Research: sources/llvm-project/clang/test/Index/targeted-fields.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/targeted-fields.h`
Purpose: tiny header intended to be textually included inside `Vector` in `targeted-top.h`. It contributes fields `z` and `w`, and targeted tests verify these fields can be annotated/cursor-resolved without forcing unrelated deserialization. Study note: because the file is not a standalone declaration context, its meaning depends on inclusion site.
