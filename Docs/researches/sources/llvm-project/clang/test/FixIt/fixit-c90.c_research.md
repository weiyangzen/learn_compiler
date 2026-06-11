# Research: sources/llvm-project/clang/test/FixIt/fixit-c90.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-c90.c`
Very small C90 fix-it regression. It relies on copying the file, applying fix-its, and recompiling with `-Werror -pedantic`; the only construct shown is a trailing comma in an enum, with comments explaining Clang treats it as a warning-level syntax issue here. Study note: this is legacy-language cleanup coverage.
