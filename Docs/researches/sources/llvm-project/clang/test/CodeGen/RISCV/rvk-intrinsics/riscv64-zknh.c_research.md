# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv64-zknh.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv64-zknh.c`
- Purpose: RV64 SHA builtin lowering coverage for both 64-bit SHA-512 ops and 32-bit SHA-256 ops.
- Important symbols: `sha512sig0/1`, `sha512sum0/1`, plus `sha256sig0/1` and `sha256sum0/1`.
- Dependencies/config: `<riscv_crypto.h>`, `+zknh`, `mem2reg`.
- Integration role: Verifies RV64 can still expose 32-bit hash builtins while also supporting native 64-bit SHA-512 instructions.
- Risks/study notes: Mixed-width coverage matters here; it checks that width-specific builtin overloads remain distinct in lowering.
