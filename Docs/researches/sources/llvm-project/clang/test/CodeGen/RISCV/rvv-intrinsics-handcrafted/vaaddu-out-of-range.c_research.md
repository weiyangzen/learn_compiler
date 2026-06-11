# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vaaddu-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vaaddu-out-of-range.c`
Purpose: unsigned counterpart to `vaadd-out-of-range.c`, validating immediate-range checking for averaging unsigned add intrinsics. Coverage spans vv/vx and mask/tail policy variants.

Important symbols/configuration: uses `vuint32m1_t` and `__riscv_vaaddu_*_u32m1*`, always with illegal immediate `5` against expected range `[0, 3]`. The test relies on `+v`, `+zfh`, and `+zvfh` feature enablement.

Dependencies/integration role: confirms that signed and unsigned builtin tables both enforce the same rounding/immediate encoding constraints. It is part of the semantic validation layer for the header intrinsic family.

Risks/study notes: because only one width/type is exercised, failures usually indicate metadata bugs shared across the whole family rather than type-specific lowering issues. Compare this with `vaadd` to study the API symmetry.
