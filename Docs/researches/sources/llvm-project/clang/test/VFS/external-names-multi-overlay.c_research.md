# Research: sources/llvm-project/clang/test/VFS/external-names-multi-overlay.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/external-names-multi-overlay.c`
Purpose: verifies that when multiple overlays are active, file names reported by preprocessing still use the external underlying path when appropriate. The split-file fixture creates directories `A` and `B`, with a directory-remap overlay from `A` to `B`. Integration role is multi-overlay path-reporting correctness.
