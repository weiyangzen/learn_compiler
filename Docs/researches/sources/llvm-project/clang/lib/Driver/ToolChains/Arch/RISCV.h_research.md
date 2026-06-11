# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/RISCV.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/RISCV.h`
Purpose: declares the RISC-V helper API for feature, ABI, arch, and CPU selection. Important API: `getRISCVTargetFeatures`, `getRISCVABI`, `getRISCVArch`, `getRISCVTargetCPU`. Study note: most RISC-V driver policy is concentrated here and in `BareMetal.cpp`, where the helpers are reused for multilib selection.
