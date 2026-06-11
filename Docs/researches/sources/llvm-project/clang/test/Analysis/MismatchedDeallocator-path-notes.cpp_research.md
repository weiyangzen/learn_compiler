# Research: sources/llvm-project/clang/test/Analysis/MismatchedDeallocator-path-notes.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/MismatchedDeallocator-path-notes.cpp`
Path-note regression for `unix.MismatchedDeallocator`. `allocIntArray` returns `new int[c]`, `test()` passes the pointer through `changePointee`, then uses `delete`, and the file checks both the warning and the path notes in text/plist form. Important dependency is the expected plist under `Inputs/expected-plists`.
