# Research: sources/llvm-project/clang/test/CodeGen/libcalls-fno-builtin.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/libcalls-fno-builtin.c`
Purpose: ensures global `-fno-builtin` and per-function `-fno-builtin-foo` disable builtin folding and attach `nobuiltin` attributes to calls. Functions `t1`-`t26` cover math, string, and stdio APIs; assembly checks ensure calls remain visible even at `-O3`. Dependencies are frontend builtin knowledge and call-site attribute emission. Integration role: protects opt-out controls for users relying on exact libc calls. Risk: the attribute list in the individual mode is long and exact; dropping one name silently weakens the guarantee.
