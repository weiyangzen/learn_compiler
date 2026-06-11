# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhu.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhu.c`
- Purpose: Same operation coverage as the overloaded variant, but for the explicit non-overloaded RVV builtins such as `__riscv_vmulhu_vv_u8mf4`.
- Symbols/config: Same `riscv64 +zve32x` codegen pipeline and `FileCheck` expectations; important symbols are the explicit builtin names and the expected `llvm.riscv.vmulhu{.mask}` calls.
- Integration/risk/study: This isolates builtin-name-to-intrinsic lowering independently of overload resolution. Comparing this file with `vmulhu-overloaded.c` is useful for studying whether failures come from builtin selection or backend lowering.
