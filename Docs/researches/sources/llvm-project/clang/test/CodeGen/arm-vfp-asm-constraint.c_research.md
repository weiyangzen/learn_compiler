# Research: sources/llvm-project/clang/test/CodeGen/arm-vfp-asm-constraint.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-vfp-asm-constraint.c`
Purpose: inline-assembly constraint test for VFP register classes. `fabs`/`sqrt` use `"=w,w"` with `%P` formatting for double-precision VFP registers, while `fabsf`/`sqrtf` use `"=t,t"` for single-precision registers.

Dependencies/integration: requires `arm-registered-target` and `-mfpmath vfp`; the `CHECK-NOT: error:` line makes this partly a parser/constraint acceptance test. Study note: this file is ABI/tooling relevant because wrong constraint classes or operand printers break inline asm interop even if normal codegen is correct.
