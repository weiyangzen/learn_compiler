# Research: sources/llvm-project/clang/lib/Headers/rdpruintrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/rdpruintrin.h`
Purpose: exposes AMD/X86 `RDPRU` register-read intrinsics.

Important symbols/configuration:
- Must come through `<x86intrin.h>`.
- `__DEFAULT_FN_ATTRS` uses `target("rdpru")`.
- Exports generic `__rdpru(int reg_id)` and named IDs/macros `__RDPRU_MPERF`, `__RDPRU_APERF`, `__mperf()`, `__aperf()`.

Dependencies:
- Uses `__builtin_ia32_rdpru`.

Integration role:
- Small convenience layer over a single builtin, with named register selectors for common performance counters.

Risks:
- Only exposes register IDs `0` and `1` symbolically here; arbitrary `reg_id` use depends on hardware/ABI rules not documented in this file.
- No fallback path.

Study notes:
- Mixed style: function wrapper for generic access, macros for fixed register helpers.
- Useful when tracing how Clang encodes named architectural registers into intrinsics.
