# Research: sources/llvm-project/clang/test/ClangScanDeps/line-directive.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/line-directive.c`
Dependency accuracy test in the presence of `#line`. `header.h` and `tu.c` remap apparent filenames to `other.h`/`other.c`, but scan-deps should still report real on-disk file dependencies rather than line-directive spellings.
