# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/SPIR.cpp

Source group: `group-004894-4e11d74efa31`
Grouped report: `Docs/researches/groups/group-004894-4e11d74efa31_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/SPIR.cpp`
- Purpose: lowers SPIR-V-oriented builtins for math operations, subgroup shuffle, workgroup/global queries, derivative ops, and explicit generic-pointer casts.
- Important symbols: `CodeGenFunction::EmitSPIRVBuiltinExpr`; math mappings include `spv_distance`, `spv_length`, `spv_reflect`, `spv_refract`, `spv_smoothstep`, `spv_faceforward`; execution-model queries map to `spv_num_workgroups`, `spv_group_id`, `spv_thread_id`, etc.
- Dependencies: `CodeGenFunction`, LLVM generic intrinsics (`llvm/IR/Intrinsics.h`), and builtin IDs from `clang/Basic/TargetBuiltins.h`.
- Integration role: provides a direct frontend-to-intrinsic mapping for SPIR-V-flavored builtins, using the source expression type to choose return types and overloads.
- Risks: type checks are mostly `assert`s, so misuse is only guarded in debug builds here; `__builtin_spirv_generic_cast_to_ptr_explicit` verifies a second integer argument exists but does not pass it into the emitted intrinsic in visible code, so that argument’s effect is not represented here except via type/selection.
- Study notes: compared with other target files, this one is thin and declarative. It is useful as a reference for “straight-through” builtin lowering with minimal ABI reshaping.
