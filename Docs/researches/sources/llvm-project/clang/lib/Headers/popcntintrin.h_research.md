# Research: sources/llvm-project/clang/lib/Headers/popcntintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/popcntintrin.h`
Purpose: exposes POPCNT count intrinsics as thin wrappers over generic Clang builtins. Important API is `_mm_popcnt_u32` and, on `__x86_64__`, `_mm_popcnt_u64`, all with `__target__("popcnt")` and `constexpr` in C++11+. Dependencies are minimal: `__builtin_popcount` and `__builtin_popcountll`. Integration role is straightforward ABI/codegen plumbing; no architecture check beyond target attributes. Study note: this header is unusually simple compared with vector intrinsics because POPCNT maps cleanly to scalar builtins.
