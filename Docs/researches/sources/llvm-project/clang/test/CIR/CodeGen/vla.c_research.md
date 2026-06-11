# Research: sources/llvm-project/clang/test/CIR/CodeGen/vla.c

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vla.c`
Purpose: broad CIR coverage for VLA allocation, cleanup, indexing, compound literals, parameter lowering, and complex-element VLAs.

Important symbols/configuration: functions `f0`..`f5`, `vla_subscript_expr`, `vla_param_2d`, and `complex_vla_cast`. Common patterns are `cir.stacksave`, dynamic `cir.alloca`, `cir.stackrestore`, size casts to `!u64i`, nested scope cleanups, and `cir.ptr_stride` for element/row addressing.

Dependencies/integration role: this is the main VLA lowering regression suite. It covers single- and multi-dimensional VLAs, VLA lifetimes inside loops, reading from VLA elements, VLA-typed parameter flattening, and casts involving `_Complex float` VLA typedefs.

Risks: visible divergences exist between CIR and OGCG integer-extension choices: CIR/LLVM often use signed extension from `int`, while OGCG checks frequently show `zext` plus separate debug-only `VLA_EXPR*` temporaries. Cleanup placement inside loops and stackrestore ordering are also fragile; the source even leaves one loop-break case disabled due to unrelated cleanup bugs.

Study notes: `f3` is the richest control-flow case because it nests per-iteration VLA lifetime inside a while loop. `vla_param_2d` shows that CIR lowers a VLA parameter as a flat pointer plus explicit row-stride math rather than preserving a first-class multidimensional array type.
