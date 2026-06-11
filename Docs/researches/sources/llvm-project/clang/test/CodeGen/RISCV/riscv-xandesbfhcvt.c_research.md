# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesbfhcvt.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesbfhcvt.c`
- Purpose: builtin-level counterpart to the C API BF16 conversion test.
- Important symbols/config: directly uses `__builtin_riscv_nds_fcvt_s_bf16` and `__builtin_riscv_nds_fcvt_bf16_s`.
- Dependencies: same `+xandesbfhcvt` feature and same `mem2reg`-normalized checks.
- Integration role: isolates builtin lowering from header wrapper correctness.
- Risks: duplicates the API test by design; divergence between builtin and wrapper behavior would need both files.
- Study notes: confirms the builtin contract is exactly the same as the public C API wrapper contract.
