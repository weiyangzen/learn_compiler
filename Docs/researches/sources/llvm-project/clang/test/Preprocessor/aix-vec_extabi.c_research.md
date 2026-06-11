# Research: sources/llvm-project/clang/test/Preprocessor/aix-vec_extabi.c

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/Preprocessor/aix-vec_extabi.c`
Purpose: validates the `__EXTABI__` macro for AIX Altivec vector ABI selection under `-mabi=vec-extabi` versus `vec-default`. Integration role: ABI-facing predefined macro coverage for PowerPC AIX. Risks/study notes: target, CPU, Altivec enablement, and ABI flag all matter.
