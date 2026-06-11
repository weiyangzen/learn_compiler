# Research: sources/llvm-project/clang/test/CodeGen/CSKY/csky-hard-abi.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/CSKY/csky-hard-abi.c`
- Purpose: validates CSKY hard-float ABI distinctions, especially when floating-point scalars/structs should use FPR-oriented lowering versus integer coercions.
- Important symbols/integration: tests for standalone FP-member structs, mixed FP/integer structs, complex values, flattenable nested arrays/empty structs/unions, register-pressure cases, and stack spill behavior. Study note: the crucial integration role is frontend ABI classification before backend register assignment; the “insufficient FPR/GPR” cases are high-value regression points.
