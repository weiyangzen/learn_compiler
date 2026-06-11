# Research: sources/llvm-project/clang/test/AST/ByteCode/codegen-cxx20.cpp

Source group: `group-005011-5e3a9dc05bfb`
Grouped report: `Docs/researches/groups/group-005011-5e3a9dc05bfb_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/codegen-cxx20.cpp`
- Purpose: tiny C++20 codegen regression ensuring a mutable lambda capture is not incorrectly treated as constant and dead-code-eliminated.
- Important symbols/configuration: `somefunc()` defines `auto foo = [a = false]() mutable { if (a) e(); }; foo();`.
- Dependencies/integration: LLVM IR checked for preserved call to `e()` under both interpreters with exceptions enabled.
- Risks/study notes: very focused bug guard: an incorrect read of mutable state during folding would remove the only side effect.
