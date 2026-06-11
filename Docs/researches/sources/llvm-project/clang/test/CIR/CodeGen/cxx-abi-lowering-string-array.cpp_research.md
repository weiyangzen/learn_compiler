# Research: sources/llvm-project/clang/test/CIR/CodeGen/cxx-abi-lowering-string-array.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx-abi-lowering-string-array.cpp`
Regression test for a CXX ABI lowering crash when a record mixes a pointer-to-data-member field and a sibling char array initialized from a string literal. Important symbols are `S::pm`, `S::buf`, and global `g`; the ABI-sensitive point is that the member pointer becomes the integer constant `4` while the string literal still lowers to a padded array initializer.
