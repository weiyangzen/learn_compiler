# Research: sources/llvm-project/clang/lib/Headers/bmi2intrin.h

Source group: `group-004932-d22039b9d641`
Grouped report: `Docs/researches/groups/group-004932-d22039b9d641_research.md`

## `sources/llvm-project/clang/lib/Headers/bmi2intrin.h`
- Purpose: defines BMI2 scalar intrinsics for bit-zero-high, parallel bit deposit/extract, and multiply-with-high-half-return.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS` adds `target("bmi2")`, and becomes `constexpr` in C++11+; 64-bit forms are gated by `__x86_64__`.
- Dependencies/integration: maps directly to builtins for `BZHI`, `PDEP`, and `PEXT`; `_mulx_u32/_mulx_u64` are implemented in C using `unsigned long long` / `unsigned __int128` rather than a builtin, preserving the API contract while letting the compiler select codegen.
- Risks/study notes: `_mulx_*` writes through caller pointers and assumes valid storage; BMI2 targeting is per-function, so including the header is not enough unless the compiler/runtime environment accepts those instructions.
