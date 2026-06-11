# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/xsfvcp.cpp

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/xsfvcp.cpp`
- Purpose: Minimal positive C++ compile smoke test for an `+xsfvcp` builtin with no diagnostics expected.
- Symbols/config: Uses `<sifive_vector.h>`, enables `+xsfvcp`, and calls `__riscv_sf_vc_xv_se_u64m1` with constant encoded fields `p27_26` and `p11_7`.
- Integration/risk/study: This complements the negative C test by confirming the header/builtin surface is usable from C++. Coverage is intentionally tiny: one builtin, one type, syntax-only.
