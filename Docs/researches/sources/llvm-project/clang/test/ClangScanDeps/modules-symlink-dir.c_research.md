# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir.c`
Symlink/canonicalization regression covering both normal modules and versioned frameworks. The key requirement is canonicalizing the module map file path (`module/module.modulemap`, `module/F.framework/...`) without rewriting the module directory in a way that breaks header lookup; multiple TUs and `-F` variants ensure the same module identity is reused.
