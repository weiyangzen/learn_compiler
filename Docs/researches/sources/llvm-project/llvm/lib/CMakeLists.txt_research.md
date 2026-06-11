# Research: sources/llvm-project/llvm/lib/CMakeLists.txt

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CMakeLists.txt`
Top-level `llvm/lib` build manifest that adds all LLVM library subdirectories, conditionally includes testing, defines component groups such as `all-targets`, `Native`, and `NativeCodeGen`, and resolves/generated component dependency fragments for `llvm-config`. Its integration role is repository-wide build composition rather than runtime behavior; study it to place `CAS`, `CGData`, and `CodeGen` in the larger library graph.
