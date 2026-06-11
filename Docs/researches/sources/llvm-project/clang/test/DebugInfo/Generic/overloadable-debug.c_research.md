# Research: sources/llvm-project/clang/test/DebugInfo/Generic/overloadable-debug.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/overloadable-debug.c`
Purpose: validates overloaded C functions get linkage names while non-overloadable K&R-style functions do not. Important symbols are `f1` with `__attribute__((overloadable))` and `f2`. Integration is name mangling into `DISubprogram(linkageName:)`; risk is ABI/mangling policy drift.
