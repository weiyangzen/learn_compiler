# Research: sources/llvm-project/clang/lib/Headers/riscv_crypto.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/riscv_crypto.h`
Purpose: exposes RISC-V scalar crypto (`Zk*`) intrinsics for AES, SHA-2, SM3, and SM4-related operations.

Important symbols/configuration:
- Capability macros: `__riscv_intrinsic_zkn`, `zknd`, `zkne`, `zknh`, `zks`, `zksed`, `zksh`.
- Gated by feature macros like `__riscv_zknd`, `__riscv_zkne`, etc., and by `__riscv_xlen`.
- Mixes macro-style intrinsics (`__riscv_aes32dsi`, `__riscv_aes64ks1i`, `__riscv_sm4ed`) with `static inline` wrappers.

Dependencies:
- Builtins cover AES round ops, key schedule helpers, SHA-256/SHA-512 sigma/sum functions, and SM3/SM4 helpers.

Integration role:
- Central façade for multiple crypto extension subsets, grouping related instruction families under one header.

Risks:
- API style is inconsistent: some intrinsics are function-like macros, some are inline functions.
- `__riscv_sm4ed` and `__riscv_sm4ks` macros include a trailing semicolon in the macro body; that can surprise callers in expression contexts.
- Several APIs only exist for one XLEN, especially AES32 vs AES64 and SHA-512 32-bit helper splits.

Study notes:
- Split the file mentally by extension family: AES decrypt (`zknd`), AES encrypt (`zkne`), shared key schedule, SHA (`zknh`), SM3 (`zksh`), SM4 (`zksed`).
- The AES32 instructions are immediate-style macros; the AES64 operations are inline wrappers.
