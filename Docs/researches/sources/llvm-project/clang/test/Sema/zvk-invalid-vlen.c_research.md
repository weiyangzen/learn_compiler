# Research: sources/llvm-project/clang/test/Sema/zvk-invalid-vlen.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/zvk-invalid-vlen.c`
Checks that some vector crypto intrinsics also require minimum `zvl*` vector-length extensions, even when the named crypto extensions are enabled. The `vuint32mf2_t`-based calls are the key symbols; risk is mismatch between RVV type legality and builtin availability diagnostics.
