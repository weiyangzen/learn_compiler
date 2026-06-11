# Research: sources/llvm-project/clang/test/ClangScanDeps/target-filename.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/target-filename.cpp`
Multi-output naming regression for make-style scanning, covering normal clang and clang-cl compile databases. The important aspect is target naming in emitted deps (`a.o`, `b.o`, `last.o`, `clangcl-*.o`, etc.) rather than content semantics; Darwin checks tolerate `SDKSettings.json` noise.
