# Research: sources/llvm-project/clang/test/ClangScanDeps/working-directory-option.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/working-directory-option.c`
Regression for `-working-directory` differing from the compilation database entry’s `directory`. `t.c` includes `h1.h` via `-I relative`, and the scan must resolve both against `DIR/cwd`; this is a path-resolution edge case that can silently misattribute dependencies if ignored.
