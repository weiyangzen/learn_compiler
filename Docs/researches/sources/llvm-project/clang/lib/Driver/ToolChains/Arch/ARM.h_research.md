# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/ARM.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/ARM.h`
Purpose: declares the ARM driver helper surface used by toolchains and linker construction. Important API: CPU/arch resolution (`getARMTargetCPU`, `getARMArch`, `getLLVMArchKindForARM`, `getLLVMArchSuffixForARM`), ABI/thread-pointer/triple mutators, feature collection, and target classification helpers; it also defines the driver-local enums `ReadTPMode` and `FloatABI`. Dependencies are minimal public driver types (`ToolChain`, `Driver`, `ArgList`, `Triple`, `ARMTargetParser`). Study note: this header marks the boundary between generic toolchain code and ARM-specific option policy, so call sites matter as much as implementations.
