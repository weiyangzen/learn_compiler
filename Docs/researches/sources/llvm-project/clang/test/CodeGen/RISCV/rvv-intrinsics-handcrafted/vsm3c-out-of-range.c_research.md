# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsm3c-out-of-range.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsm3c-out-of-range.c`
- Purpose: Negative test for SiFive/RVV crypto builtin immediate validation, rejecting `33` for `__riscv_vsm3c_vi_u32m2*` where the valid range is `[0, 31]`.
- Symbols/config: Requires `+zvksh +experimental` in addition to the base vector/fp features; tests both normal and `_tu` forms with `-fsyntax-only -verify`.
- Integration/risk/study: The visible scope is narrow but important: it proves frontend range checking for a crypto control immediate before codegen. No IR or functional crypto semantics are tested here.
