# Research: sources/linux/arch/mips/boot/tools/relocs.c

## Purpose
Shared implementation for the MIPS `relocs` host utility that reads ELF relocation metadata, emits compact relocation tables, and can strip relocation sections from the input image.

## Important APIs/Data Structures
- Key functions: `regex_skip_reloc()`, `regex_init()`, `elf16_to_cpu()`, `elf32_to_cpu()`, `cpu_to_elf32()`, `elf64_to_cpu()`, `read_ehdr()`, `read_shdrs()`, `read_strtabs()`, `read_symtabs()`
- Data structures/types: `struct relocs`, `struct section`
- Notable macros/constants: `ElfW`, `_ElfW`, `__ElfW`, `Elf_Addr`, `Elf_Ehdr`, `Elf_Phdr`, `Elf_Shdr`, `Elf_Sym`, `REL_TYPE`, `le16_to_cpu`

## Control Flow
The main pipeline is `process()`: compile the skip regex, read the ELF header, section headers, string tables, symbol tables, and relocation sections, optionally dump relocation statistics, emit relocations in text or binary format, and optionally remove relocation sections from the ELF file.

## Dependencies
- Representative call dependencies: `regex_skip_reloc()` -> `regexec()`; `regex_init()` -> `regcomp()`, `regerror()`, `die()`; `elf16_to_cpu()` -> `le16_to_cpu()`, `be16_to_cpu()`; `elf32_to_cpu()` -> `le32_to_cpu()`, `be32_to_cpu()`

## Integration Points
Included by `relocs_32.c` and `relocs_64.c` to build specialized 32-bit and 64-bit processors. Driven from `relocs_main.c`.

## Risks
- As host-tool code, it must handle malformed binaries carefully or it can emit unusable boot artifacts.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
