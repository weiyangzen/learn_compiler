# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64GlobalISelUtils.cpp

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64GlobalISelUtils.cpp`
- Implements small AArch64-specific GlobalISel helper routines used across the pipeline rather than in one pass.
- Important functions: `getAArch64VectorSplat`/`getAArch64VectorSplatScalar` extend generic splat detection to `AArch64::G_DUP`; `isCMN` recognizes `0 - y` compare shapes; `tryEmitBZero` rewrites zero `G_MEMSET` to `G_BZERO` when supported/beneficial; `extractPtrauthBlendDiscriminators` cracks pointer-auth discriminator forms into constant/address parts; `changeFCMPPredToAArch64CC` and `changeVectorFCMPPredToAArch64CC` map LLVM FP predicates to AArch64 condition codes.
- Dependencies are generic GISel utilities, target lowering/libcall info, IR compare predicates, and AArch64 condition-code definitions.
- Integration role: these helpers encapsulate repeated pattern-matching and target condition-code translation so call lowering, instruction selection, and combines can share the same logic.
- Risks/study notes: the helpers are small but semantic; predicate mapping and ptrauth discriminator extraction are easy places for silent miscompiles if operand conventions change.
