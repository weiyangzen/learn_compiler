# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-inline-asm.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-inline-asm.c`
- Purpose: coverage for SystemZ inline-asm operand classes across memory, immediates, FP registers, and hard-register tied operands.
- Important symbols/config: `test_store_*`/`test_load_*` check `m/Q/R/S/T`; `test_mI`, `test_dJa`, `test_rK`, `test_rL`, `test_M` exercise immediate/register constraints; `test_f16/f32/f64/f128` validate FP register class `f`; `test_physregs` ensures tied hard-register uses are emitted untied as `"={r7},{r7}"`.
- Dependencies/integration: depends on IR inline asm signatures and operand modifiers such as `elementtype(i32)` and proper scalar/FP return types. It touches frontend parsing plus LLVM inline asm lowering contracts.
- Risks/study notes: `test_f128` is notable because `long double` is materialized via loads/stores around an `fp128` asm call, unlike simpler scalar cases. `test_physregs` documents a backend constraint: TwoAddress cannot handle tied physreg uses.
