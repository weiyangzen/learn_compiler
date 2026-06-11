# Research: sources/llvm-project/clang/lib/Driver/ToolChains/CSKYToolChain.cpp

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/CSKYToolChain.cpp`
Purpose: implements the CSKY ELF toolchain around GCC-install discovery, sysroot/path setup, runtime library selection, system include population, and final link command construction. Important symbols: `CSKYToolChain` constructor, `computeSysRoot`, `GetDefaultRuntimeLibType`, `AddClangSystemIncludeArgs`, `addLibStdCxxIncludePaths`, and `CSKY::Linker::ConstructJob`; dependencies are `Generic_ELF`, GCC installation/multilib helpers, filesystem/path APIs, and common linker helpers. Integration role: this is the CSKY-specific toolchain wrapper that pairs the arch helper logic with a concrete sysroot layout and linker script/library policy (`crt0.o`, `crti.o`, `crtbegin*`, `-lc`, `-lsemi` or `-lnosys`). Risks/study notes: sysroot inference returns empty if the expected directory does not exist; C++ link support is explicitly incomplete (`TODO`); behavior changes materially depending on whether a GCC installation is found.
