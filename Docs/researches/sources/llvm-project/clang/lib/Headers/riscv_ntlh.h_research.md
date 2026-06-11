# Research: sources/llvm-project/clang/lib/Headers/riscv_ntlh.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/riscv_ntlh.h`
Purpose: exposes RISC-V `Zihintntl` non-temporal locality hint intrinsics/constants.

Important symbols/configuration:
- Defines `__riscv_intrinsic_zihintntl`.
- Hard errors unless `__riscv_zihintntl` is defined.
- Defines enum constants `__RISCV_NTLH_INNERMOST_PRIVATE`, `__RISCV_NTLH_ALL_PRIVATE`, `__RISCV_NTLH_INNERMOST_SHARED`, `__RISCV_NTLH_ALL`.
- Exposes `__riscv_ntl_load` and `__riscv_ntl_store` as direct builtin macros.

Dependencies:
- Builtins `__builtin_riscv_ntl_load` and `__builtin_riscv_ntl_store`.

Integration role:
- Extremely small feature-gated header for locality-hint builtins.

Risks:
- No wrapper type checking beyond the builtin signature.
- Since the APIs are macros bound directly to builtins, debugging and symbol lookup are less transparent than with inline wrappers.

Study notes:
- The header is mostly a capability gate plus hint-level constants.
- Useful to treat as a declarative mapping, not an implementation file.
