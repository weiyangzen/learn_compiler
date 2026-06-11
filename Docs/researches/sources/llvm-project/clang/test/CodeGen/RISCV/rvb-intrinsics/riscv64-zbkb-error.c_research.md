# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/riscv64-zbkb-error.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/riscv64-zbkb-error.c`
- Purpose: Negative test for RV64 rejecting 32-bit-only Zbkb zip/unzip builtins.
- Important symbols: `zip_unzip` intentionally triggers two `expected-error` diagnostics for `__builtin_riscv_zip_32` and `__builtin_riscv_unzip_32`.
- Dependencies/config: `-target-feature +zbkb -S -verify`, plus `<stdint.h>`.
- Integration role: Verifies frontend width-specific availability checks for cryptographic/bit-permutation builtins.
- Risks/study notes: This is purely a semantic gate test; if headers ever expose these names too broadly, this file is supposed to catch it immediately.
