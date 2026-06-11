# Research: sources/llvm-project/clang/test/OpenMP/declare_simd_aarch64.c

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_simd_aarch64.c`
- Purpose: target-specific ABI test for `declare simd` on AArch64 Advanced SIMD, verifying emitted vector function symbols and lane selection.
- Important symbols/config: many declared functions (`foo`, `bar`, `baz`, `foo_int`, `simple_*`, `a01/a02`, `b01..b03`, `c01/c02`, `sincos`, `foo2..foo4`, `DoRGB`); checks on mangled vector ABI names like `_ZGVnN4v_*`, `_ZGVnM8uv_*`.
- Dependencies: AArch64 vector function ABI, Neon lane constraints, OpenMP SIMD cloning.
- Integration role: ensures Clang derives correct vector variants from types and clauses (`inbranch`, `uniform`, `linear`, `aligned`, `simdlen`).
- Risks/study notes: non-power-of-two `simdlen(6)` is intentionally filtered for some cases; symbol spelling is the whole contract here.
