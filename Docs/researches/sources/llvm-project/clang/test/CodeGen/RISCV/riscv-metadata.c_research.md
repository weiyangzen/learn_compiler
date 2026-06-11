# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-metadata.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-metadata.c`
- Purpose: verifies emitted `"target-abi"` module metadata and default ABI inference.
- Important symbols/config: RUN variants cover explicit and implicit ILP32/ILP32F/ILP32D and LP64/LP64F/LP64D, plus `-target-cpu` cases.
- Dependencies: no code body needed; tests cc1 target setup.
- Integration role: ensures ABI selection is reflected in IR module flags even when derived from enabled FP features or CPU defaults rather than explicit `-target-abi`.
- Risks: default-ABI policy changes would invalidate multiple cases.
- Study notes: shows that RV32 with `+f +d` defaults to `ilp32d`, while RV64 without FP defaults to `lp64`.
