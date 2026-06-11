# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_str.c

Source group: `group-005114-6ce2ed13816e`
Grouped report: `Docs/researches/groups/group-005114-6ce2ed13816e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_str.c`
- Purpose: tests whole-ZA store helpers `svstr_za` and `svstr_vnum_za`.
- Important symbols/configuration: wrappers are annotated `__arm_in("za")`; RUN lines compile C and C++ with `+sme`.
- Dependencies: FileCheck matches `@llvm.aarch64.sme.str.p0`; no predicate conversion is needed because these intrinsics store ZA state by slice base plus vnum selector.
- Integration role: verifies that `svstr_za(slice_base, ptr)` is lowered as `svstr_vnum_za(..., 0)`, that constant `vnum` values are passed through directly, and that variable `int64_t vnum` is truncated to the intrinsic’s `i32` selector operand.
- Study notes: the file deliberately covers `vnum` constants `0`, `15`, and `16`, so the frontend is not enforcing an immediate range restriction at this layer.
- Risks: this is pure lowering coverage. It does not validate any pointer stepping or memory layout conventions beyond the single intrinsic call shape.
