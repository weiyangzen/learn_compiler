# Research: sources/llvm-project/clang/lib/Driver/ToolChains/MipsLinux.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/MipsLinux.cpp`
- Purpose: defines a Linux-derived MIPS toolchain variant that prefers LLVM components and a sysrooted libc++ flow.
- Important symbols: `MipsLLVMToolChain` ctor, `computeSysRoot`, `GetCXXStdlibType`, `addLibCxxIncludePaths`, `AddCXXStdlibLibArgs`, `getCompilerRT`.
- Dependencies: `Linux` base class, MIPS ABI helpers from `Arch/Mips.h`, multilib detection via `findMIPSMultilibs`, filesystem/path helpers.
- Integration role: selects multilibs, rewrites library search to `sysroot/usr/lib<abi-suffix>`, forces libc++, and constructs compiler-rt paths under resource-dir plus multilib OS suffix.
- Risks: only libc++ is accepted; compiler-rt naming hardcodes `"mips"` in the basename, so nonstandard packaging or arch naming mismatches could break runtime lookup.
- Study notes: the key design is “multilib-selected sysroot first, GCC only as optional runtime-lib default”; compare `GetDefaultRuntimeLibType` in the header.
