# Research: sources/llvm-project/clang/cmake/caches/Apple-stage2.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/Apple-stage2.cmake`
Main Apple stage2 distribution preset: enables X86/ARM/AArch64, Apple vendor metadata, modules, externalized debuginfo, Xcode toolchain generation, LTO, distribution components, libc++ header-only runtime packaging, and lit XML output. Important symbols are `LLVM_TOOLCHAIN_TOOLS`, `LLVM_TOOLCHAIN_UTILITIES`, `LLVM_DISTRIBUTION_COMPONENTS`, and runtime install toggles. Integration role is Apple-style release/toolchain assembly; risks are tight coupling to Apple packaging expectations and duplicated `LLVM_CREATE_XCODE_TOOLCHAIN` settings.
