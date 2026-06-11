# Research: sources/llvm-project/clang/test/Preprocessor/riscv-atomics.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-atomics.c`
Purpose: checks which GCC-style atomic lock-free and compare-and-swap macros are predefined for RISC-V targets when atomic capabilities are present. It compares RV32 and RV64 under `rv*i a` and `rv*i_zalrsc`.

Important symbols/configuration: required macros include `__GCC_ATOMIC_*_LOCK_FREE`, `__GCC_ATOMIC_TEST_AND_SET_TRUEVAL`, and `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_1/2/4`; RV64 additionally requires 64-bit forms like `__GCC_ATOMIC_LLONG_LOCK_FREE` and `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_8`. The test uses `%clang --target=riscv{32,64}-unknown-linux-gnu -march=... -E -dM`.

Dependencies/integration role: depends on target-feature parsing and predefined macro generation for RISC-V atomic support. It is a compact ABI-facing contract for portable atomic code that keys off GCC-compatible macros.

Risks/study notes: the interesting design point is that both `a` and `zalrsc` configurations are treated as sufficient here. RV32 vs RV64 width differences are the main semantic distinction.
