# Research: sources/llvm-project/llvm/include/llvm/Analysis/ValueLattice.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ValueLattice.h`
- **Purpose:** Defines `ValueLatticeElement`, LLVM’s lattice carrier for sparse/value-flow analyses over constants, undef, ranges, and overdefined states.
- **Important symbols/configuration:** States are `unknown`, `undef`, `constant`, `notconstant`, `constantrange`, `constantrange_including_undef`, `overdefined`. `MergeOptions` controls undef inclusion and widening thresholds. Key APIs: constructors/factories (`get`, `getNot`, `getRange`, `getOverdefined`), predicates, `mark*` mutators, `mergeIn`, `intersect`, `getCompare`, `asConstantInteger`, `asConstantRange`, stream printer. The storage is a tagged union of `Constant *` or `ConstantRange`; `NumRangeExtensions` tracks widening.
- **Dependencies:** `ConstantRange`, `Constants`, compiler support macros, `DataLayout`, compare predicates.
- **Integration role:** Fundamental data type for value-tracking analyses such as lazy value info and interprocedural propagation where exact constants may degrade into ranges or overdefined.
- **Risks:** Manual union lifetime management is delicate but explicit via `destroy()`, copy/move constructors, and state transitions. Widening can intentionally collapse precision to `overdefined` after repeated range growth. `undef` is treated specially and can merge into constants/ranges, which callers must interpret carefully.
- **Study notes:** Distinguish `mergeIn` from `intersect`: `mergeIn` is CFG/path join, `intersect` is combining independent facts at one point. Integer constants prefer range representation in some paths, especially for vector integers.
