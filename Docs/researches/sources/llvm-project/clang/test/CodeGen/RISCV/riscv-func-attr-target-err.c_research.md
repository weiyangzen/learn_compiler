# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-func-attr-target-err.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-func-attr-target-err.c`
- Purpose: negative coverage for function-level `target(...)` handling and RVV feature requirements.
- Important symbols/config: builtin `__riscv_vsetvl_e8m8`, RVV typedefs `vint32m1_t`, `vfloat32m1_t`, `vfloat64m1_t`, and duplicate `arch=`, `cpu=`, `tune=` in target strings.
- Dependencies: `<riscv_vector.h>` with base features lacking vector support; diagnostics are checked with `FileCheck`.
- Integration role: ensures per-function target attributes gate builtin/type availability and reject ambiguous attribute strings.
- Risks: diagnostic spellings are exact-match sensitive.
- Study notes: distinguishes minimum required extensions: `zve32x` for integer RVV types/builtins, `zve32f` for `f32`, `zve64d` for `f64`.
