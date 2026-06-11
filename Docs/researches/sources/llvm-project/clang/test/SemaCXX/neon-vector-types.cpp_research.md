# Research: sources/llvm-project/clang/test/SemaCXX/neon-vector-types.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/neon-vector-types.cpp`
- `Purpose / integration`: NEON vector type semantic test for reinterpret-style pointer conversions and constant lane extraction builtin diagnostics.
- `Key points`: `float32x4_t` interop with plain `vector_size(16)` alias `VFLOAT` is accepted; template `test<I>` uses `__builtin_neon_vgetq_lane_f32` and errors when `I` is out of range. Target-specific dependency is `thumbv7` with `+neon`.
