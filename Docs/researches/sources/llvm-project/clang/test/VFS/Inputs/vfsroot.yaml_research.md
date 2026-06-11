# Research: sources/llvm-project/clang/test/VFS/Inputs/vfsroot.yaml

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/Inputs/vfsroot.yaml`
Purpose: full virtual filesystem root fixture that remaps source files, direct/indirect include roots, a broken framework replacement, and a module cache path. It disables fallthrough and external names, so only declared virtual paths should exist. Risks/study: this is the highest-level VFS test fixture; it defines the root filesystem semantics for `vfsroot-*` tests.
