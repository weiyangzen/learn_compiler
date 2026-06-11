# Research: sources/llvm-project/clang/test/DebugInfo/Generic/debug-prefix-map.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-prefix-map.c`
Purpose: extensive path-rewrite test for `-fdebug-prefix-map` / `-ffile-prefix-map`, including headers, compilation dir, sysroot, relative replacements, and overlapping map precedence. Important config is the multiple run lines and checks `CHECK-X/CHECK-Y/CHECK-REMAP-Y`. Integration is debug path canonicalization across `DIFile`, `DICompileUnit(sysroot:)`, and included headers; risk is high because of path separator/platform normalization subtleties.
