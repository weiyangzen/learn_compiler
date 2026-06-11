# Research: sources/llvm-project/clang/lib/Driver/ToolChains/AVR.h

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/AVR.h`
- Purpose: declarations for `AVRToolChain` and its linker tool.
- Important symbols/config:
  - `AVRToolChain` overrides system includes, target options, compiler-rt path generation, native LLVM support, and linker construction; it also exposes `findAVRLibcInstallation()` and cached GCC install path access.
  - `tools::AVR::Linker` is a concrete `Tool` named `avr-ld` with `ConstructJob`.
- Dependencies: `Generic_ELF`, `InputInfo`, `Tool`, `ToolChain`.
- Integration role: declares AVR as a specialized ELF target with custom runtime/include/link behavior, but no custom assembler in this subset.
- Risks: `GCCInstallPath` is stored as `StringRef`; correctness depends on the referenced storage lifetime established by the implementation.
- Study notes: use this header to locate the AVR-specific override set before reading the large MCU/linker logic in `AVR.cpp`.
