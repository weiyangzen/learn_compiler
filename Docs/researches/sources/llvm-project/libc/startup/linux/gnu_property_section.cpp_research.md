# Research: sources/llvm-project/libc/startup/linux/gnu_property_section.cpp

## Purpose
Provides startup runtime implementation for `sources/llvm-project/libc/startup/linux/gnu_property_section.cpp`, participating in process or image entry before user `main` runs.

## Important APIs/Data Structures
Defines exact-layout `Elf32/Elf64_ProgramPropertyNote` and `Elf32/Elf64_ProgramProperty` structs; implements `GnuPropertySection::parse`.

## Control Flow
`GnuPropertySection::parse` validates the PT_GNU_PROPERTY program header, casts the note layout, checks names/type/size bounds, iterates property entries with alignment checks, and records x86 shadow-stack support when the feature bitmap is present.

## Dependencies
Includes: `startup/linux/gnu_property_section.h`, `hdr/elf_proxy.h`, `hdr/link_macros.h`, `src/__support/CPP/string_view.h`, `src/__support/macros/config.h`, `src/string/memory_utils/utils.h`.

## Integration Points
Used from Linux startup when scanning program headers; architecture-specific behavior is gated by target macros.

## Risks
All parsing is over raw ELF memory; incorrect bounds or alignment checks would create startup crashes or mis-detected CPU/security features.

## Test/Build Signals
Build with Linux startup and targeted ELF property tests or binaries containing PT_GNU_PROPERTY sections are the important signals.
