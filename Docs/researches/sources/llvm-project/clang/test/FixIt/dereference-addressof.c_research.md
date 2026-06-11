# Research: sources/llvm-project/clang/test/FixIt/dereference-addressof.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/dereference-addressof.c`
Exercises fix-it suggestions for pointer/integer and pointer/value mismatches in calls and assignments. Important cases are “take the address with `&`”, “dereference with `*`”, and “remove `&`/`*`” across parameters and assignments; the workflow copies the file, applies `-fixit`, then recompiles pedantically. Study note: this is a behavioral validation of edit applicability, not parseable-fixit text.
