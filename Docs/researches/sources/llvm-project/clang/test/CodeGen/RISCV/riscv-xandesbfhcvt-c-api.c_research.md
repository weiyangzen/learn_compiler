# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesbfhcvt-c-api.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesbfhcvt-c-api.c`
- Purpose: verifies Andes BF16 conversion C API wrappers lower to primitive IR conversions when `+xandesbfhcvt` is enabled.
- Important symbols/config: includes `<riscv_nds.h>` and tests `__riscv_nds_fcvt_s_bf16` / `__riscv_nds_fcvt_bf16_s`.
- Dependencies: checks after `mem2reg`; expects `fpext bfloat -> float` and `fptrunc float -> bfloat`.
- Integration role: ensures vendor header APIs map to Clang builtin semantics without extra call overhead.
- Risks: very narrow coverage; assumes these wrappers remain pure frontend builtins rather than library calls.
- Study notes: this extension currently lowers to generic IR conversion ops, not custom LLVM intrinsics.
