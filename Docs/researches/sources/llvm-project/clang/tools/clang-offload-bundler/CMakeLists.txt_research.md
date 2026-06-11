# Research: sources/llvm-project/clang/tools/clang-offload-bundler/CMakeLists.txt

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-offload-bundler/CMakeLists.txt`
Purpose: build recipe for `clang-offload-bundler`. Important configuration: only needs BinaryFormat/Object/Support/TargetParser plus `clangBasic` and `clangDriver`. Integration role: thin CLI around the existing OffloadBundler API rather than its own heavy implementation. Risks/study notes: `intrinsics_gen` is a hard dependency even though the tool itself is primarily bundling logic.
