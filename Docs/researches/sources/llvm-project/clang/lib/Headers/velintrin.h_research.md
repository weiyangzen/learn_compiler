# Research: sources/llvm-project/clang/lib/Headers/velintrin.h

Source group: `group-004942-63a052cfac33`
Grouped report: `Docs/researches/groups/group-004942-63a052cfac33_research.md`

## `sources/llvm-project/clang/lib/Headers/velintrin.h`
- Purpose: top-level VE VEL intrinsic header that defines VE vector and mask register types, exposes shuffle codes, and assembles the public API by including generated builtin mappings and helper routines.
- Important symbols/configuration: `__vr` is a 2048-byte vector register type; `__vm`, `__vm256`, `__vm512` are boolean mask vector types selected differently for C99 vs C++; `enum VShuffleCodes` provides 16 shuffle selector constants; `_vel_pack_f32p`, `_vel_pack_f32a`, `_vel_pack_i32`, and VM512 extract/insert macros are convenience entry points.
- Dependencies: includes `velintrin_gen.h` for the bulk intrinsic name mapping and `velintrin_approx.h` for hand-written helpers; hard-fails unless compiling as C99 or C++.
- Integration role: this is the umbrella VE header consumers include to get stable `_vel_*` names backed by Clang VE builtins.
- Risks/study notes: the API is mostly macro aliases to builtins, so debugging/type diagnostics can be thin; `_vel_pack_i32` explicitly packs two 32-bit values into a 64-bit word with high/low lane ordering that callers must match.
