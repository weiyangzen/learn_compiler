# Research: sources/llvm-project/clang/test/CodeGen/arm-cde-vfp.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-cde-vfp.c`
Purpose: tests scalar floating-point CDE intrinsics using integer-typed wrapper APIs. Functions like `__arm_vcx{1,2,3}{,a}_u32` and `__arm_vcx{1,2,3}{,a}d_u64` bitcast integers to `float`/`double`, call `llvm.arm.cde.vcx*.f32/f64`, then bitcast results back. Integration role is frontend builtin lowering; risk is that the integer API surface could accidentally lose its bitwise reinterpret semantics.
