# Research: sources/llvm-project/clang/lib/Driver/MultilibBuilder.cpp

Source group: `group-004899-efd7b1d00586`
Grouped report: `Docs/researches/groups/group-004899-efd7b1d00586_research.md`

## `sources/llvm-project/clang/lib/Driver/MultilibBuilder.cpp`
- Purpose: builder-style helper for composing `Multilib` and `MultilibSet` programmatically instead of loading YAML.
- Important symbols:
  - `normalizePathSegment`: canonicalizes suffixes to `""` or `/path` form, stripping trailing `.` components.
  - `MultilibBuilder`: mutable holder for GCC/OS/include suffixes plus flag list; `isValid` rejects contradictory flag polarity for the same logical flag.
  - `MultilibSetBuilder::Maybe` and `Either`: generate combinatorial multilib sets by composing alternatives.
  - `compose`: concatenates suffixes and appends flags from base + new segment.
- Dependencies: `tools::addMultilibFlag` from `CommonArgs`, LLVM path and regex utilities.
- Integration role: convenience construction layer for toolchains that define multilib matrices in code.
- Risks:
  - Composition can explode combinatorially as `Either` chains grow.
  - `FilterOut` operates only on `gccSuffix()` regex matches, so it may remove entries based on one path dimension while leaving OS/include assumptions implicit.
- Study notes: `Maybe` is just `Either(M, opposite-flags-only variant)`, so “absence” of a feature is represented by negated flags, not by an empty state.
