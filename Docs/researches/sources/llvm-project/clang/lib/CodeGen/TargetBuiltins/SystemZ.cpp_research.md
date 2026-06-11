# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/SystemZ.cpp

Source group: `group-004894-4e11d74efa31`
Grouped report: `Docs/researches/groups/group-004894-4e11d74efa31_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/SystemZ.cpp`
- Purpose: lowers SystemZ transactional-memory and vector builtins, preferring generic LLVM IR when semantics match and falling back to target intrinsics when needed.
- Important symbols: `EmitSystemZIntrinsicWithCC` handles builtins whose last argument is a pointer receiving the condition code from an intrinsic that returns `{result, cc}`; `EmitSystemZBuiltinExpr` covers `tbegin/tabort/non_tx_store`, vector clz/ctz/rotate/sqrt/fma/abs/round/min/max/bswap, and a large macro list of CC-producing intrinsics.
- Dependencies: `llvm/IR/IntrinsicsS390.h`, standard LLVM intrinsics (`ctlz`, `cttz`, `fshl`, `sqrt`, `fma`, `bswap`, rounding ops), and constrained-FP support.
- Integration role: converts builtin APIs into either common IR or `s390_*` intrinsics, and marshals post-instruction condition codes back through pointer outputs expected by the C builtin surface.
- Risks: some floating-point builtins only optimize specific constant `M4`/`M5` control combinations and otherwise fall back to target intrinsics; there is an explicit `FIXME` about constrained handling for one fallback path; CC-output builtins assume the final pointer argument is writable and correctly typed.
- Study notes: this file shows a deliberate optimization strategy: when a SystemZ builtin is semantically expressible with standard IR, Clang emits generic IR to expose more optimization opportunities.
