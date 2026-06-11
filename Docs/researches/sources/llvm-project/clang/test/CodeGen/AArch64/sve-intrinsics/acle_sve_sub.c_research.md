# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sub.c

Source group: `group-005143-727bbe61babf`
Grouped report: `Docs/researches/groups/group-005143-727bbe61babf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sub.c`
- Purpose: exhaustive CodeGen coverage for `svsub*` ACLE intrinsics across integer and floating-point types, scalar-immediate `_n_` forms, and predicate policies `_z`, `_m`, `_x`.
- Important symbols/config: `MODE_ATTR` adds `__arm_streaming` under SME; `SVE_ACLE_FUNC` switches between full and overloaded spellings; `RUN` lines exercise C/C++, normal/overloaded forms, SVE codegen, and basic assembly acceptance under SVE/SME.
- Dependencies: `arm_sve.h`; LLVM AArch64 SVE intrinsics such as `llvm.aarch64.sve.sub*`, `fsub*`, `sub.u*`, and `convert.from.svbool.*`; `FileCheck` patterns depend on `opt -passes=mem2reg,tailcallelim`.
- Integration role: verifies Clang lowers ACLE subtraction APIs to the expected LLVM IR shape, including predicate narrowing for non-8-bit lanes, zeroing via `select` for `_z`, passthrough for `_m`, and “don’t-care/unchecked” lowering via `.u` intrinsics for `_x`.
- Risks: highly brittle to IR spelling or lowering strategy changes; the generated checks lock in exact intrinsic choice and operand order. `_x` forms intentionally rely on undefined inactive lanes, so the test is about lowering contract, not semantic safety.
- Study notes: scalar forms broadcast with `insertelement` + `shufflevector`; 8-bit predicates use raw `svbool_t`, wider lanes require `convert.from.svbool`; floating-point subtraction maps to `fsub`/`fsub.u`, while integer uses `sub`/`sub.u`.
