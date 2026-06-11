# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir-from-module-incremental.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir-from-module-incremental.c`
Incremental symlink canonicalization test: first scan builds `Mod` through canonical `include/module`, second scan reaches it only via `include/symlink-to-module`. The stable requirement is one PCM with canonical modulemap path and identical explicit-module rsp output across scans, showing hash/modulemap resolution is symlink-insensitive when the dependency is discovered transitively.
