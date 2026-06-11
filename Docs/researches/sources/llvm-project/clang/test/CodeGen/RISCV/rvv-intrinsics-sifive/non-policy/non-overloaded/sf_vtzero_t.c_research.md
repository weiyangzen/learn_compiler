# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtzero_t.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtzero_t.c`
- Purpose: Verifies non-overloaded tile-zeroing builtins lower to `llvm.riscv.sf.vtzero.t.i64`.
- Important symbols/config: Wrappers vary only by encoded element width and matrix width suffixes (`e8w1`, `e8w2`, `e8w4`, `e16w1`, `e16w2`, `e16w4`, `e32w1`, `e32w2`, `e64w1`). The first argument is always literal `0`; checks assert backend-immediate pairs like `(3,1)`, `(4,2)`, `(6,1)`.
- Dependencies/integration: Requires `+xsfmmbase` and `+zve64x`. This is mostly testing header builtin definitions and constant encoding into the LLVM intrinsic call.
- Risks/study notes: Coverage is encoding-oriented, not semantic. If header macros change immediate mapping, this file should fail quickly.
