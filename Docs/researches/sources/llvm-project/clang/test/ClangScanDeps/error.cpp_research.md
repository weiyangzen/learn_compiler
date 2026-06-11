# Research: sources/llvm-project/clang/test/ClangScanDeps/error.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/error.cpp`
Another error-propagation test. One case scans a missing TU, the other a TU including a missing header; the test ensures scan-deps prefixes diagnostics with the “while scanning dependencies for …” context and preserves underlying Clang errors.
