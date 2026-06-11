# Research: sources/llvm-project/clang/test/CodeGen/patchable-function-entry.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/patchable-function-entry.c`
Purpose: companion test for `patchable_function_entry` and `-fms-hotpatch`, checking the core IR attributes without section handling. Important symbols are the same family of functions plus `f20decl`; dependencies are AArch64/x86_64 lowering and Windows hotpatch mode. Integration role: ensures source attributes map to LLVM `patchable-function-entry`, `patchable-function-prefix`, or `patchable-function` metadata correctly; risk is target- and option-specific attribute policy drift.
