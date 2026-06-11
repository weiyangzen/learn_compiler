# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/LoongArch.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/LoongArch.h`
Purpose: exposes the LoongArch helper API for feature/ABI/CPU selection. Important API: `getLoongArchTargetFeatures`, `getLoongArchABI`, `postProcessTargetCPUString`, and `getLoongArchTargetCPU`. Study note: the header is thin; most semantics live in option precedence and parser interactions in the implementation.
