# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbkb.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbkb.c`
- Purpose: Tests Zbkb bit/byte permutation helpers through the public header surface.
- Important symbols: `brev8_32/64`, plus RV32-only `zip` and `unzip`.
- Dependencies/config: `<riscv_bitmanip.h>`, `+zbkb`, `mem2reg`, and `__riscv_xlen` guards.
- Integration role: Verifies wrapper-to-intrinsic lowering for byte reversal and bit interleave/deinterleave operations.
- Risks/study notes: Width gating is the main semantic point: `zip/unzip` are only present in the RV32 half of the file, matching the negative RV64 test elsewhere.
