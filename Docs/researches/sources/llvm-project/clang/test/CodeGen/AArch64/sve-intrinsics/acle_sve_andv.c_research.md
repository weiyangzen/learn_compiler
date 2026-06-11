# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_andv.c

Source group: `group-005123-5a57d913b326`
Grouped report: `Docs/researches/groups/group-005123-5a57d913b326_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_andv.c`
Purpose: Tests horizontal AND reductions `svandv_*` lowering to scalar-returning `@llvm.aarch64.sve.andv.*` intrinsics.  
Important symbols/config: `MODE_ATTR` again allows SME streaming acceptance; type coverage spans signed and unsigned 8/16/32/64-bit vectors; wider element widths require `svbool_t` conversion intrinsics before reduction.  
Dependencies/integration: validates Clang’s reduction builtin mapping and return-type handling from scalable vector inputs to scalar outputs.  
Risks/study notes: only vector-to-scalar reduction is tested, with no predicate-result boolean reduction; failures would usually indicate frontend intrinsic mapping or predicate-width conversion regressions.
