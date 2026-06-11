# Research: sources/llvm-project/clang/test/Driver/hexagon-hvx.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hexagon-hvx.c`
Purpose: exhaustive Hexagon HVX option-resolution suite. Important configuration covers enabling/disabling HVX, inferring HVX version from `-mhvx` plus CPU, explicit `-mhvx=vNN`, conflict resolution with later flags, HVX length selection (`64b`/`128b`), qfloat/ieee-fp subfeatures, and diagnostics when subfeatures are used without HVX. Integration role: central specification for Hexagon vector feature precedence in the driver. Risks/study notes: large precedence matrix is easy to regress; this is the main study file for Hexagon target-feature option semantics.
