# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_rev.c

Source group: `group-005140-992738e4b640`
Grouped report: `Docs/researches/groups/group-005140-992738e4b640_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_rev.c`
Purpose: codegen coverage for unpredicated `svrev*` ACLE lane-reversal intrinsics across integer, unsigned, FP, predicate, and bf16 types.

- Important symbols/config: `MODE_ATTR` adds `__arm_streaming` under SME; `SVE_ACLE_FUNC` switches between full-name and overloaded-form spellings; RUN lines exercise C/C++, SVE/SME, and both overloaded modes.
- Dependencies/integration: includes `<arm_sve.h>` and checks lowering either to generic `llvm.vector.reverse.*` for data vectors or target intrinsics like `llvm.aarch64.sve.rev.b16/b32/b64` for predicate-width-specific reversals.
- Risks/study notes: `svbool_t` behaves differently from data vectors, with `b8` using generic vector reverse but `b16/b32/b64` using AArch64 SVE-specific intrinsics. Good file to study the boundary between type-generic reversal and predicate-layout-aware reversal.
