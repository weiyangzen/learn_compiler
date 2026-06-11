# Research: sources/llvm-project/clang/lib/Headers/riscv_nds.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/riscv_nds.h`
Purpose: exposes Andes-specific RISC-V intrinsics for performance bit-search/mismatch ops and bf16 conversion.

Important symbols/configuration:
- Capability macros: `__riscv_intrinsic_xandesbfhcvt`, `__riscv_intrinsic_xandesperf`.
- `__DEFAULT_FN_ATTRS` is plain `always_inline,nodebug`.
- Performance ops under `__riscv_xandesperf`, split by `__riscv_xlen`: `ffb`, `ffzmism`, `ffmism`, `flmism`.
- bf16 conversion ops under `__riscv_xandesbfhcvt`: `__riscv_nds_fcvt_s_bf16`, `__riscv_nds_fcvt_bf16_s`.

Dependencies:
- Andes-specific builtins; bf16 API depends on `__bf16` type support.

Integration role:
- Vendor extension bridge, keeping Andes intrinsics separate from standard RISC-V extension headers.

Risks:
- Meaning of the mismatch-search mnemonics is not self-evident from wrapper code alone.
- `__bf16` availability is assumed by the compiler environment; this header does not guard it further.

Study notes:
- The file is a good example of small vendor-specific intrinsic islands inside Clang headers.
- Fixed-width return types differ with XLEN (`int32_t` vs `int64_t`) for the perf helpers.
