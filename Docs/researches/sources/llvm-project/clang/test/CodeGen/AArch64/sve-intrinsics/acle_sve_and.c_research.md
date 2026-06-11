# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_and.c

Source group: `group-005123-5a57d913b326`
Grouped report: `Docs/researches/groups/group-005123-5a57d913b326_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_and.c`
Purpose: Large CodeGen matrix for predicated bitwise-AND intrinsics, covering signed/unsigned integer vectors, predicate vectors, scalar-broadcast forms, and `_z/_m/_x` policy variants.  
Important symbols/config: `MODE_ATTR` becomes `__arm_streaming` under SME, so the same source is accepted for `+sve` and `+sme`; `SVE_ACLE_FUNC` enables overloaded/non-overloaded API coverage; checks distinguish `llvm.aarch64.sve.and`, `and.u`, and `and.z`, plus `convert.from.svbool` when lane widths shrink from `svbool_t`.  
Dependencies/integration: depends on `<arm_sve.h>`, Clang predicate-lowering rules, scalar splat generation (`insertelement`/`shufflevector`), and exact LLVM intrinsic selection for zeroing vs merging vs “don’t-care” forms.  
Risks/study notes: heavily shape-sensitive and auto-generated, so benign IR canonicalization changes can break it; useful for learning SVE predicate semantics because `_z` inserts explicit zeroing, `_m` preserves inactive lanes via merge, and `_x` uses `.u` intrinsics representing unspecified inactive-lane behavior.
