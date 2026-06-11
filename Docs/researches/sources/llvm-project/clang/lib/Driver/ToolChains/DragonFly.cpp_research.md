# Research: sources/llvm-project/clang/lib/Driver/ToolChains/DragonFly.cpp

Source group: `group-004903-6b3b5898a43b`
Grouped report: `Docs/researches/groups/group-004903-6b3b5898a43b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/DragonFly.cpp`
- Purpose: DragonFly BSD toolchain implementation for direct assembler/linker invocation on ELF targets.
- Important symbols/config:
  - `dragonfly::Assembler::ConstructJob` forwards assembler flags and adds `--32` for 32-bit builds on `pc64`.
  - `dragonfly::Linker::ConstructJob` constructs ELF link lines with sysroot, dynamic linker, CRT objects, OpenMP/C++/Fortran runtimes, pthread/libc/libgcc selection, PIE/shared/static handling.
  - `DragonFly` constructor seeds program/file search paths, notably `/usr/lib`, `/usr/lib/gcc80`, and driver-relative locations.
  - `AddClangSystemIncludeArgs` and `addLibStdCxxIncludePaths` define builtin and system include roots.
- Dependencies visible here:
  - Generic driver helpers: `claimNoWarnArgs`, `AddLinkerInputs`, `addOpenMPRuntime`.
  - Base class `Generic_ELF` from `Gnu.h`.
  - LLVM path utilities and option parsing.
- Integration role:
  - Platform adapter from generic Clang driver phases to DragonFly base system tools and filesystem layout.
  - Hardcodes DragonFly-specific startup files (`crt1.o`, `Scrt1.o`, `gcrt1.o`, `crtbegin*.o`, `crtn.o`) and dynamic loader path `/usr/libexec/ld-elf.so.2`.
- Risks:
  - Search paths and GCC runtime path are version-pinned to `gcc80`; toolchain drift on newer DragonFly installs could break headers/libs.
  - Runtime library ordering is delicate, especially `libgcc`/`libgcc_pic`, profiling CRT, and Fortran dependencies.
  - The code assumes base system `as`/`ld` semantics for `--32` and `elf_i386`.
- Study notes:
  - Compare with other BSD/GNU ELF toolchains to see what is DragonFly-specific versus inherited.
  - The linker function is the main behavioral surface; include handling is minimal.
