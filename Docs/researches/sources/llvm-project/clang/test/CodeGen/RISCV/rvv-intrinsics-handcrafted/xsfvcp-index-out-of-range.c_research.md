# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/xsfvcp-index-out-of-range.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/xsfvcp-index-out-of-range.c`
- Purpose: Large negative test suite for SiFive `+xsfvcp` builtins, checking constant-integer requirements and immediate/field range validation across many `sf_vc_*` entry points.
- Symbols/config: Uses `<sifive_vector.h>`, enables `+xsfvcp`, and defines helper macros for encoded field widths (`p27_26`, `p24_20`, `p11_7`, `simm5`) plus overflow values. Diagnostics cover visible ranges like `[0,3]`, `[0,31]`, and `[-16,15]`.
- Integration/risk/study: This is frontend encoding validation for a broad custom-instruction surface, not IR lowering. Because the file is huge and repetitive, it has clear copy/paste risk; one visible inconsistency is the `sf_vc_v_fv` block’s first negative test calling the `_se` builtin instead of the non-`_se` name.
