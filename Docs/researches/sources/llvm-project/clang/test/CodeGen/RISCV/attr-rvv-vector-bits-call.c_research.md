# Research: sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-call.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-call.c`
- Purpose: verifies call/return compatibility between sizeless RVV types and fixed-length RVV types created with `riscv_rvv_vector_bits`, plus direct intrinsic calls using mixed fixed/scalable operands.
- Important symbols/config: `fixed_int32m1_t`, `fixed_float64m1_t`, `fixed_bool1_t`, `fixed_bool4_t`; `sizeless_callee`, `fixed_callee`, and `*_caller` functions probe ABI-neutral identity paths; `RUN` uses `-mvscale-min=max=4`.
- Dependencies/integration: includes `<riscv_vector.h>` and calls RVV builtins `__riscv_vadd`, `__riscv_vfadd`, `__riscv_vmand`, which lower to `llvm.riscv.*` intrinsics.
- Observed behavior: fixed and sizeless forms of the same logical RVV type share the same scalable LLVM IR signature here, so identity calls become trivial `ret` paths; builtin VL arguments are derived from `__riscv_v_fixed_vlen` divided by element or mask ratio.
- Risks/study notes: this is a narrow ABI/codegen equivalence check, not a semantic VL-safety test. For masks, the expected VL constants differ materially (`256` for `bool1`, `64` for `bool4`), which is easy to get wrong when reviewing frontend lowering.
