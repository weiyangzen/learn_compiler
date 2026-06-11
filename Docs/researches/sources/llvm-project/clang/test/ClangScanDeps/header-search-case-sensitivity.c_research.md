# Research: sources/llvm-project/clang/test/ClangScanDeps/header-search-case-sensitivity.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/header-search-case-sensitivity.c`
Case-preservation regression for reused `FileManager` state on case-insensitive filesystems. Two TUs visit `DIR/dir2/ARM` and `DIR/dir2/arm`; the test ensures dependency output preserves the user-visible spelling `ARM/upper.h` rather than a cached lowercase variant.
