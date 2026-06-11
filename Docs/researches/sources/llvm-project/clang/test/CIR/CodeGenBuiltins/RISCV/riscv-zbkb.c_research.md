# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zbkb.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zbkb.c`
Purpose: checks Zbkb bit-manipulation builtins for byte reverse and bit interleave/deinterleave lowering.

Important symbols/configuration: feature `+zbkb`; always tests `__builtin_riscv_brev8_32`, conditionally tests `zip/unzip` on rv32 and `brev8_64` on rv64. CIR emits target-named llvm intrinsics such as `"riscv.brev8"`, `"riscv.zip"`, `"riscv.unzip"`.

Dependencies/integration role: straightforward builtin-to-intrinsic mapping test across CIR and LLVM. It ensures target-feature recognition and XLEN gating are wired correctly.

Risks/study notes: the asymmetry between rv32-only `zip/unzip` and rv64-only `brev8_64` is the main thing to remember. No behavioral edge cases beyond mapping are exercised.
