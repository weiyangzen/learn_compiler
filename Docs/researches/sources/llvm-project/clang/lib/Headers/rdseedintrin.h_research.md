# Research: sources/llvm-project/clang/lib/Headers/rdseedintrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/rdseedintrin.h`
Purpose: exposes Intel `RDSEED` hardware random-seed instructions.

Important symbols/configuration:
- Must be included via `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS` uses `target("rdseed")`.
- Functions: `_rdseed16_step`, `_rdseed32_step`, and `_rdseed64_step` on `__x86_64__`.
- Return value is success flag `1/0`; random data is written through pointer.

Dependencies:
- Builtins `__builtin_ia32_rdseed16_step`, `32_step`, `64_step`.

Integration role:
- Header-only API for seed-grade hardware RNG access, distinct from register-return intrinsics.

Risks:
- Callers must handle failure/retry loops.
- Output memory is zeroed on failure per documented pseudocode, so consumers must not treat unchanged output as success.

Study notes:
- This header documents the architectural ready/not-ready protocol clearly in pseudocode.
- Width-specific split mirrors the instruction encoding family.
