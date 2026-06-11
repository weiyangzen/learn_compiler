# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELF.h

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELF.h`
Purpose: master ELF format definition header for LLVM. It defines primitive ELF types, on-disk structs for headers/sections/symbols/relocations/program headers/dynamic entries/notes, plus a very large registry of generic and target-specific constants.

Important symbols/configuration: `Elf32_*`/`Elf64_*` aliases, `Elf32_Ehdr`/`Elf64_Ehdr`, `Elf32_Shdr`/`Elf64_Shdr`, `Elf32_Sym`/`Elf64_Sym`, `Elf32_Rel[a]`/`Elf64_Rel[a]`, `Elf32_Phdr`/`Elf64_Phdr`, `Elf32_Dyn`/`Elf64_Dyn`; helpers like `checkMagic()`, symbol/reloc bitfield accessors, `decodePPC64LocalEntryOffset`, `Elf_Crel`, and conversion APIs such as `convertArchNameToEMachine`, `convertTripleArchTypeToEMachine`, `convertNameToOSABI`.

Dependencies: `StringRef`, `Triple`, `Compiler.h`, standard integer/string/type traits headers, plus many X-macro include files under `ELFRelocs/*.def` and `DynamicTags.def`.

Integration role: this is the ABI-facing constant/struct source every ELF parser, dumper, assembler, linker, and object writer in LLVM depends on. The `.def` includes let one header generate a unified relocation enum surface across architectures.

Risks: layout correctness is critical because these are raw on-disk structs; spec drift is a recurring concern, especially for target-specific flags, note types, and the explicitly marked experimental values like `SHT_CREL`; duplicate numeric spaces and aliases are intentional in places, so downstream code must key on the right context, not just raw integers.

Study notes: the file mixes generic ELF ABI with LLVM extensions (`SHT_LLVM_*`) and many architecture supplements. The macro pattern is central: `#define ELF_RELOC(...)` then include arch lists. Pay attention to the split between generic ELF enums and processor-specific `e_flags`, `st_other`, section types, and note/property namespaces.
