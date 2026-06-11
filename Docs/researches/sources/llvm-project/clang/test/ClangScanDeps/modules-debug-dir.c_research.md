# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-debug-dir.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-debug-dir.c`
Checks that current-directory optimization strips `-fdebug-compilation-dir` from module commands so module debug info does not embed the TU’s cwd. After generating a module rsp from scan output, `llvm-dwarfdump` confirms no `DW_AT_comp_dir`.
