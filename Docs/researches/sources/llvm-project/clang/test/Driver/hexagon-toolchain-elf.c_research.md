# Research: sources/llvm-project/clang/test/Driver/hexagon-toolchain-elf.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hexagon-toolchain-elf.c`
Purpose: massive Hexagon ELF toolchain regression suite covering include paths, `-nostd*` controls, CPU/version-specific library directories, linker choice, startup files, `-static`/`-shared`, `-nolibc`, `-moslib`, linker passthrough options, PIC/small-data thresholds, PIE, external assembler flags, reserved registers/features, defaults like `-fno-use-init-array`, and ThinLTO plugin options. Dependencies include the fixture Hexagon tree and both `ld`/`hexagon-link`/`ld.lld` paths. Integration role: definitive platform contract for bare-metal Hexagon ELF. Risks/study notes: this is the highest-density Hexagon driver test; use it to trace how CPU, PIC, small-data, and libc-selection decisions interact.
