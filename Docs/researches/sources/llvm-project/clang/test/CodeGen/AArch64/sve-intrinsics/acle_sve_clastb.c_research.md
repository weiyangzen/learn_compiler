# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_clastb.c

Source group: `group-005124-dd109676dcb9`
Grouped report: `Docs/researches/groups/group-005124-dd109676dcb9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_clastb.c`
- Purpose: companion to `clasta.c`, but for `svclastb` “last before” selection semantics.
- Important symbols/config: same broad type/mode matrix as `clasta`, including scalar-return `_n_` variants and bf16 warning cases.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.clastb.*`, `clastb.n.*`, `convert.from.svbool`; same scalar bitcast pattern for integer-by-bitwidth forms.
- Integration role: ensures `svclastb` is routed separately from `svclasta` while preserving the same calling/lowering conventions.
- Risks: same as `clasta`: bf16 declaration warnings are intentionally tested, and the scalar integer forms depend on backend intrinsic typing details.
- Study notes: best read side-by-side with `clasta.c`; almost all structure is identical except the intrinsic family name, which makes it a strong regression pair.
