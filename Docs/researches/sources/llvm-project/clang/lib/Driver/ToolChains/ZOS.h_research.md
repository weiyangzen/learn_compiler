# Research: sources/llvm-project/clang/lib/Driver/ToolChains/ZOS.h

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/ZOS.h`
Declares the z/OS driver surface: `tools::zos::Assembler`, `tools::zos::Linker`, and `toolchains::ZOS`, with explicit overrides for PIC/PIE defaults, default DWARF version, runtime/stdlib choice, include injection, target options, and tool construction. Integration is standard Clang driver inheritance from `Tool` and `ToolChain`, with `/bin/ld` as the default linker and non-integrated CPP for assembler/linker jobs. Study notes: this header is the contract for the `.cpp` behavior, and it shows z/OS is modeled as an external-toolchain target rather than a custom integrated pipeline.
