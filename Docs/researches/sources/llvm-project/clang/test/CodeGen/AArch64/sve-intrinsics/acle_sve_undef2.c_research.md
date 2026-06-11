# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef2.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef2.c`
Purpose: same pattern as `acle_sve_undef.c`, but for tuple-returning `svundef2_*` builtins returning `x2` SVE aggregates. Checks exact LLVM IR aggregate return types like `{ <vec>, <vec> } undef`, plus C/C++ mangling and `+sve`/`+sme` acceptance with `-fclang-abi-compat=latest`.
Important symbols/config: wrappers such as `test_svundef2_s8` through `test_svundef2_bf16`; `MODE_ATTR` again exercises streaming mode compatibility. Integration role is ABI-sensitive coverage for tuple ACLE constructors. Risk: aggregate return layout is ABI-coupled, so these tests are brittle by design if tuple representation changes.
