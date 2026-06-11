# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-full-by-mod-name.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full-by-mod-name.c`
By-name module scan for one root module with direct/transitive dependencies. The split module tree is minimal; the point is that scan-deps emits a full module closure with proper `clang-module-deps`, `file-deps`, and no translation units.
