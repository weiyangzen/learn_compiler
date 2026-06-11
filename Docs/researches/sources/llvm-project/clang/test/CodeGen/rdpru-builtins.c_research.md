# Research: sources/llvm-project/clang/test/CodeGen/rdpru-builtins.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/rdpru-builtins.c`
Purpose: verifies x86 `rdpru` builtin wrappers and direct builtin calls lower to `llvm.x86.rdpru` with correct register IDs. Important symbols are `test_rdpru`, `test_mperf`, `test_aperf`, and `test_direct_calls_to_builtin_rdpru`; dependencies are `<x86intrin.h>`, `+rdpru` or `znver2`. Integration role: builtin-to-intrinsic mapping test for a target-specific instruction family; risk is low.
