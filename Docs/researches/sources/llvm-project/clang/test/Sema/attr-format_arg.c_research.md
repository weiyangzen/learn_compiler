# Research: sources/llvm-project/clang/test/Sema/attr-format_arg.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-format_arg.c`
Purpose: checks `format_arg` propagation into subsequent `printf` checking. Important symbols are `f`, `h`, and `g`, where `printf` sees transformed format strings and still diagnoses empty strings or missing arguments. Integration role: ensures Clang marks return values from annotated functions as format strings for later calls. Study note: multiple `format_arg` attributes on `h` make both source parameters eligible for format validation.
