# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/PPC.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/PPC.h`
Purpose: declares PPC driver helpers and the local enums `FloatABI` and `ReadGOTPtrMode`. Important API: assembler mode lookup, float ABI, GOT mode, target feature collection, and ABI-argument probing. Study note: this is a small but central interface because PPC toolchain/linker code can stay generic once these helpers normalize policy.
