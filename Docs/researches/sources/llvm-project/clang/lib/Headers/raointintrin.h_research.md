# Research: sources/llvm-project/clang/lib/Headers/raointintrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/raointintrin.h`
Purpose: exposes x86 RAO-INT atomic read-modify-write instructions as intrinsic wrappers.

Important symbols/configuration:
- Must be included via `<x86gprintrin.h>`.
- `__DEFAULT_FN_ATTRS` uses `target("raoint")`.
- 32-bit intrinsics: `_aadd_i32`, `_aand_i32`, `_aor_i32`, `_axor_i32`.
- 64-bit variants under `__x86_64__`: `_aadd_i64`, `_aand_i64`, `_aor_i64`, `_axor_i64`.

Dependencies:
- Builtins `__builtin_ia32_aadd32/64`, `aand32/64`, `aor32/64`, `axor32/64`.

Integration role:
- Provides named intrinsics for specialized atomic update instructions intended for contention/weak-ordering use cases.

Risks:
- Comments explicitly warn about poor performance on hot single-threaded data.
- Semantics are “store result back” only; there is no returned prior value, unlike many standard atomics.
- Type surface is plain `int`/`long long *`, so callers must manage aliasing/alignment/concurrency expectations themselves.

Study notes:
- Good example of Clang headers documenting ISA intent and performance caveats directly in the intrinsic wrapper.
- The file is purely wrapper logic; ordering semantics live in the hardware instruction definition, not in extra C-level fences here.
