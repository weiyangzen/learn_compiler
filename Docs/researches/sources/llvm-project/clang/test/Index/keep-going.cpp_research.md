# Research: sources/llvm-project/clang/test/Index/keep-going.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/keep-going.cpp`
Recovery/keep-going fixture around missing includes. It intentionally misses `missing1.h` and `missing2.h`, defines template `A<T>` plus derived `B`/`C`, then includes valid `foo.h`; run lines check both emitted include directives and continued type info for later declarations, with and without `CINDEXTEST_EDITING`. Integration role is resilient AST/index production after fatal include errors.
