# Research: sources/llvm-project/clang/test/CIR/CodeGen/fp-math-precision-opts.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/fp-math-precision-opts.c`
- Purpose: tests when builtin `cosf` lowers to library calls versus IR intrinsics under `-fmath-errno`, `-ffast-math`, `-O1`, `#pragma float_control(precise, ...)`, and `__attribute__((optnone))`.
- Important symbols: `test_normal`, `test_precise`, `test_fast`, `test_optnone`. The key CIR op is `cir.cos`; LLVM parity is `@llvm.cos.f32` versus `@cosf`.
- Dependencies/integration: spans CIR emission, CIR->LLVM lowering, and classic codegen to ensure optimization and semantic flags propagate consistently.
- Risks/study notes: the file is specifically about precision/errno policy, not numeric correctness. `test_fast` shows optimization level matters: `precise off` alone is not enough without `-O1`.
