# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-attr-builtin-alias-err.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-attr-builtin-alias-err.c`
- Purpose: negative test for `clang_builtin_alias` on RVV intrinsics when the wrapper signature does not match use-site types.
- Important symbols/config: `vadd_generic` aliases `__builtin_rvv_vadd_vv_i8m1`; `test` passes `vint8m2_t` operands and expects an incompatible-parameter diagnostic.
- Dependencies: `<riscv_vector.h>` and `+v`; uses `FileCheck` only to pin the error text.
- Integration role: ensures alias-based wrappers preserve strict type checking and do not silently retarget to a different LMUL.
- Risks: depends on exact spelling of RVV typedef aliases in diagnostics.
- Study notes: this validates type-system behavior around builtin aliasing, not the alias codegen path itself.
