# Research: sources/llvm-project/clang/lib/Driver/ToolChains/MipsLinux.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/MipsLinux.h`
- Purpose: declares the LLVM-oriented MIPS/Linux toolchain API.
- Important symbols: `MipsLLVMToolChain`, overrides for system includes, C++ stdlib type/libs, compiler-rt path computation, sysroot computation, default linker/runtime selection.
- Dependencies: extends `Linux`, relies on inherited GCC installation detection for `GetDefaultRuntimeLibType`.
- Integration role: advertises `ld.lld` as default and switches between `libgcc` and `compiler-rt` depending on whether a GCC install is detected.
- Risks: small surface, but it assumes callers accept a libc++-only toolchain contract.
- Study notes: the header is a concise map of what differs from generic Linux: sysrooting, runtime selection, and libc++ enforcement.
