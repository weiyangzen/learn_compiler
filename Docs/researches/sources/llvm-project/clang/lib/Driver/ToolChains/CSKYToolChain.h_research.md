# Research: sources/llvm-project/clang/lib/Driver/ToolChains/CSKYToolChain.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/CSKYToolChain.h`
Purpose: declares `CSKYToolChain` and its `tools::CSKY::Linker`. Important API: target-option/include/runtime overrides plus the private `computeSysRoot`, and the linker’s `ConstructJob`. Study note: together with `Arch/CSKY.cpp`, this header shows a clean split between option-to-feature lowering and actual filesystem/linker orchestration.
