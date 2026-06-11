# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SampleProfileLoaderBaseUtil.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SampleProfileLoaderBaseUtil.h`
Purpose: declares shared command-line knobs and utility helpers for sampled PGO loader implementations. Important symbols: `SampleCoverageTracker`, coverage-related extern `cl::opt`s, `callsiteIsHot`, and `createFSDiscriminatorVariable`. Dependencies include `FunctionSamples`, `ProfileSummaryInfo`, `Module`, dense maps, and line-location tracking. Study note: this file is supporting infrastructure for coverage/accounting rather than the propagation algorithm itself.
