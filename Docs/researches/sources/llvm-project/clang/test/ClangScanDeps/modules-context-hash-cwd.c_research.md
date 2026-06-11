# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-cwd.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-cwd.c`
Optimization-sensitive context-hash test for working-directory pruning. Several CDB variants change only the compiler cwd or add relative paths; with `-optimize-args=all` hashes should collapse when safe, but not when relative-path-sensitive arguments remain or cwd optimization is disabled.
