# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv32-int128-abi.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv32-int128-abi.c`
- Purpose: verifies forced `__int128` support on RV32 is represented directly in IR ABI signatures.
- Important symbols/config: single function `f_int128(__int128_t)` compiled with `-fforce-enable-int128`.
- Dependencies: `FileCheck` only matches `define dso_local i128`.
- Integration role: regression coverage that frontend type enablement and ABI plumbing allow 128-bit integer scalar parameters/returns on 32-bit RISC-V.
- Risks: very narrow; does not test calling-convention decomposition beyond the IR type surface.
- Study notes: the test explicitly trusts the backend to lower `i128`; it only checks Clang does not reject or scalarize it away.
