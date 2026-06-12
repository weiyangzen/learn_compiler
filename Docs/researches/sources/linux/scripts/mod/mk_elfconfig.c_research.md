# Research: sources/linux/scripts/mod/mk_elfconfig.c

## Purpose
`mk_elfconfig.c` reads a target object header and prints preprocessor definitions describing the target ELF class and byte order.

## Important APIs/Data Structures
It reads an `Elf32_Ehdr` from stdin and emits `#define KERNEL_ELFCLASS` plus `#define KERNEL_ELFDATA`. It checks `EI_CLASS` and `EI_DATA` against ELF constants.

## Control Flow
`main()` performs a single `fread()`, switches on class and data encoding, prints recognized defines, and returns failure for unknown or unreadable headers.

## Dependencies
It depends on host `<elf.h>` and a valid target ELF object supplied by the Makefile rule.

## Integration Points
Generated `elfconfig.h` is included by `modpost.h`, selecting `Elf32_*` or `Elf64_*` types and relocation macros for all host-side module parsing.

## Risks
It reads only an `Elf32_Ehdr`, relying on the common initial ELF identification fields. Non-ELF or truncated input fails early.

## Test/Build Signals
Successful output contains valid C defines for `KERNEL_ELFCLASS` and `KERNEL_ELFDATA`.
