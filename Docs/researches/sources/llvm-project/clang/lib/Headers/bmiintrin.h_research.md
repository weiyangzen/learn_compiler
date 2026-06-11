# Research: sources/llvm-project/clang/lib/Headers/bmiintrin.h

Source group: `group-004932-d22039b9d641`
Grouped report: `Docs/researches/groups/group-004932-d22039b9d641_research.md`

## `sources/llvm-project/clang/lib/Headers/bmiintrin.h`
- Purpose: provides BMI1 intrinsics plus relaxed `TZCNT` entry points that are intentionally usable even without `target("bmi")`.
- Important symbols/configuration: header accepts inclusion via `<x86intrin.h>` or `<immintrin.h>`; `__RELAXED_FN_ATTRS` omits target attributes for `tzcnt`; `__DEFAULT_FN_ATTRS` adds `target("bmi")` for `andn`, `bextr`, `blsi`, `blsmsk`, and `blsr`; 64-bit variants are under `__x86_64__`.
- Dependencies/integration: mixes builtin-backed wrappers (`__builtin_ia32_tzcnt_*`, `__builtin_ia32_bextr_*`) with pure-C bit tricks for several BMI1 ops, relying on the target attribute to steer instruction selection and ABI-compatible inline expansion.
- Risks/study notes: the relaxed `tzcnt` policy is intentional because TZCNT aliases BSF on non-BMI hardware, but flag behavior differs, so users must know whether they depend on flags or only the numeric result; visible documentation has minor typos/malformed comments (`_bls4_u32`, truncated `\see`), suggesting this file should be read as API surface rather than authoritative prose.
