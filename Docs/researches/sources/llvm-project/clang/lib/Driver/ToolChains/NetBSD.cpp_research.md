# Research: sources/llvm-project/clang/lib/Driver/ToolChains/NetBSD.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/NetBSD.cpp`
- Purpose: implements NetBSD-specific GNU assembler/linker command construction plus include/library policy.
- Important symbols: `netbsd::Assembler::ConstructJob`, `netbsd::Linker::ConstructJob`, `NetBSD` ctor, `GetDefaultCXXStdlibType`, `GetExceptionModel`, `getSupportedSanitizers`.
- Dependencies: arch helpers for ARM/MIPS/SPARC, generic ELF/GNU driver helpers, sanitizer/XRay/OpenMP/Fortran runtime helpers, VFS.
- Integration role: maps triples/ABI/env to assembler flags and linker emulations, selects crt objects, dynamic linker path, per-arch library subdirs, and libc++ vs libstdc++ defaults.
- Risks: ABI-sensitive branches for ARM and MIPS are easy to regress; `useLibgcc` is arch-gated and affects unwinding/runtime link semantics; library path setup assumes NetBSD’s multi-ABI directory conventions.
- Study notes: the constructor’s `getFilePaths()` setup and the linker’s emulation switch are the main NetBSD-specific policy points.
