# Research: sources/llvm-project/clang/test/SemaCXX/warn-sysheader-macro.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-sysheader-macro.cpp`
Purpose: regression test that system-header macro expansions do not trigger unactionable syntactic warnings like `-Wshadow`, `-Wold-style-cast`, or `-Wc++20-designator`. The file self-includes under `#pragma clang system_header` to create the system-macro context; integration is warning suppression by source origin while still allowing semantic warnings like divide-by-zero.
