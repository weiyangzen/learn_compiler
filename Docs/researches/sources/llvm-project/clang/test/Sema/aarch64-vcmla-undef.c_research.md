# Research: sources/llvm-project/clang/test/Sema/aarch64-vcmla-undef.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-vcmla-undef.c`
Header-availability negative test for FP64 complex NEON intrinsics on AArch64 with `+neon +v8.3a`. By calling `vcmla*`/`vcmlaq*` and rotated variants for `float64x1_t/float64x2_t`, it asserts those names remain undeclared in `<arm_neon.h>`. Integration role is guarding header surface area, not target features; risk is that any future header addition intentionally breaks this file.
