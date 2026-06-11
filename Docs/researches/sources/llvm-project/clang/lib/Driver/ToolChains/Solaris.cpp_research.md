# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Solaris.cpp

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Solaris.cpp`
- Purpose: implements Solaris assembler/linker behavior, linker-path selection between Solaris `ld` and GNU `ld`, GCC-install-derived include/lib paths, and Solaris-specific runtime quirks.
- Important symbols: `solaris::isLinkerGnuLd`, `solaris::Linker::getLinkerPath`, `solaris::Linker::ConstructJob`, `getSolarisLibSuffix`, `Solaris` ctor, `addLibStdCxxIncludePaths`.
- Dependencies: `Generic_ELF`, `GCCInstallation`, Solaris/GNU linker differences, language standard parsing, sanitizer/OpenMP/Fortran helpers.
- Integration role: chooses linker implementation and emulation, adds Solaris start files (`values-X*.o`, `crt*`), handles PIE differences between GNU and Solaris ld, injects `libatomic` workaround on 32-bit SPARC, and uses GCC installation info for libstdc++ headers/libs.
- Risks: strong behavioral split between `/usr/bin/ld` and `/usr/gnu/bin/ld`; language-standard-dependent `values-*` object selection is niche and easy to overlook; sanitizer TLS relaxation workaround is Solaris-ld-specific.
- Study notes: this file is one of the richer platform integrations; linker choice is the first branch to understand.
