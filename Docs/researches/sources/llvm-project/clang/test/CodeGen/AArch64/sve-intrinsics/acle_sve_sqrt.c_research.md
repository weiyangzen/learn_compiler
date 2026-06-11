# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sqrt.c

Source group: `group-005141-da53a4311948`
Grouped report: `Docs/researches/groups/group-005141-da53a4311948_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sqrt.c`
- Purpose: tests predicated floating-point square-root intrinsics for f16/f32/f64 across `_z`, `_m`, and `_x` policy variants.
- Important symbols/configuration: same `MODE_ATTR` and `SVE_ACLE_FUNC` macro scheme as other SVE tests; all runs use `-fclang-abi-compat=latest` and cover overloaded/non-overloaded C/C++ forms.
- Codegen pattern under test: all forms lower to `llvm.aarch64.sve.fsqrt.*`, differing only in the inactive operand passed to the intrinsic: `zeroinitializer` for `_z`, the explicit `inactive` vector for `_m`, and `undef` for `_x`.
- Dependencies/integration: relies on `svbool_t` conversion intrinsics for non-16-lane predicate widths and validates ACLE policy semantics at IR level.
- Risks/study notes: this file is mainly about preserving inactive-lane semantics; if frontend lowering swaps `_z/_m/_x` policies, the IR operand differences here will catch it.
