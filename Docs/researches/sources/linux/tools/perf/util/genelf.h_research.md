# Research: sources/linux/tools/perf/util/genelf.h

## Purpose
`genelf.h` declares the JIT ELF writer interfaces and selects architecture-specific ELF class, machine, endian, and libelf type/function aliases.

## Important APIs and Data Structures
- `jit_write_elf` writes a JIT code ELF image.
- `jit_add_debug_info` is declared under `HAVE_LIBDW_SUPPORT`.
- `GEN_ELF_ARCH`, `GEN_ELF_CLASS`, and `GEN_ELF_ENDIAN` are selected from compiler architecture and byte-order macros.
- ELF helper aliases map `elf_newehdr`, `elf_newphdr`, `elf_getshdr`, `Elf_Ehdr`, `Elf_Phdr`, `Elf_Shdr`, `Elf_Sym`, and symbol info macros to 32-bit or 64-bit variants.
- `GEN_ELF_TEXT_OFFSET` places `.text` after the ELF and program headers, rounded to 16 bytes.

## Control Flow
Compilation chooses one architecture block, one endian block, and one class block. `genelf.c` then uses the generic aliases and constants without repeating architecture conditionals.

## Dependencies
The header expects ELF constants/types from libelf/elf headers to be visible in users and includes Linux math helpers for `round_up`.

## Integration Points
`genelf.c` and `genelf_debug.c` include this header to share architecture and class decisions. JIT dump support depends on the exported writer declarations.

## Risks
Unsupported architectures fail compilation with `#error`. New architectures require choosing the correct `EM_*` and ELF class. The alias macros can surprise code that needs both 32-bit and 64-bit ELF APIs in the same compilation unit.

## Test and Build Signals
Cross-compile coverage is important for every architecture branch. Generated ELF validation should confirm machine type, class, endian, and text offset for each supported target.
