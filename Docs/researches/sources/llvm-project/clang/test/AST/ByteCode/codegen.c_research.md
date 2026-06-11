# Research: sources/llvm-project/clang/test/AST/ByteCode/codegen.c

Source group: `group-005011-5e3a9dc05bfb`
Grouped report: `Docs/researches/groups/group-005011-5e3a9dc05bfb_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/codegen.c`
- Purpose: C codegen checks for pointer arithmetic and offsetof-like expressions folded into globals/statics.
- Important symbols/configuration: `Z1`, `Z2` pointer-int arithmetic constants, struct offset expression `A`, and static local `i23` from `&(((struct X *)0)->a[1])`.
- Dependencies/integration: `-emit-llvm | FileCheck` with and without new interpreter.
- Risks/study notes: relies on target pointer width and C’s historical constant-folding of null-based address expressions; useful for backend-visible constant materialization.
