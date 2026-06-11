# Research: sources/llvm-project/clang/lib/Driver/ToolChains/FreeBSD.cpp

Source group: `group-004904-47228f610c3b`
Grouped report: `Docs/researches/groups/group-004904-47228f610c3b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/FreeBSD.cpp`
- Purpose: implements FreeBSD-specific assembler/linker job construction plus `FreeBSD` toolchain defaults for library paths, include paths, PIE, unwind tables, and sanitizer support.
- Important symbols/configuration: `freebsd::Assembler::ConstructJob` adds arch-specific assembler flags (`--32`, `-a32`, MIPS `-march/-mabi`, ARM float ABI, SPARC asm mode) and rewrites `-ffile-prefix-map`/`-fdebug-prefix-map` to `--debug-prefix-map`. `freebsd::Linker::ConstructJob` selects PIE/shared/static behavior, hardcodes `/libexec/ld-elf.so.1`, chooses linker emulations per arch, injects CRT objects (`crt1.o`, `Scrt1.o`, `crtbegin*.o`, `crtend*.o`), and orders runtime libs around C/C++/Fortran/sanitizer/XRay/OpenMP handling. Profiling uses `_p` suffixed libs only when OS major is nonzero and `< 14`.
- Dependencies/integration: heavily reuses `Generic_ELF`/driver helpers such as `addLTOOptions`, `AddLinkerInputs`, `addSanitizerRuntimes`, `addOpenMPRuntime`, `AddAssemblerKPIC`, and arch helpers from `Arch/ARM.h`, `Arch/Mips.h`, `Arch/Sparc.h`. `AddCudaIncludeArgs`/`AddHIPIncludeArgs` forward to inherited CUDA/ROCm installation detectors.
- Risks/study notes: many hardcoded ABI/runtime conventions are FreeBSD-version- and arch-sensitive; link ordering is deliberate and subtle; profiling behavior changes at FreeBSD 14; 32-bit library path probing depends on `/usr/lib32/crt1.o` existence under the sysroot.
