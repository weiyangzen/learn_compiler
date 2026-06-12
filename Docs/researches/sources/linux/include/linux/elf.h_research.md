# Research: sources/linux/include/linux/elf.h

## Purpose
Provides kernel-internal ELF type aliases, personality/start-thread defaults, GNU property parsing hooks, coredump extra-note hooks, and architecture permission-adjustment hooks.

## Important APIs/Data Structures
Defines `elfhdr`, `elf_phdr`, `elf_shdr`, `elf_note`, `elf_addr_t`, `Elf_Half`, and `Elf_Word` according to `ELF_CLASS`. Key hooks are `elf_read_implies_exec()`, `SET_PERSONALITY`, `SET_PERSONALITY2`, `START_THREAD`, `ARCH_SETUP_ADDITIONAL_PAGES`, `elf_coredump_extra_notes_size()`, `elf_coredump_extra_notes_write()`, `arch_parse_elf_property()`, and `arch_elf_adjust_prot()`. `struct gnu_property` describes internal NT_GNU_PROPERTY payload entries.

## Control Flow
ELF loaders include this header to normalize 32/64-bit names, establish process personality, set the initial thread state, parse optional GNU property notes, and adjust mapping protections. Missing architecture features compile to no-op defaults.

## Dependencies
Includes `linux/types.h`, `asm/elf.h`, and `uapi/linux/elf.h`.

## Integration Points
Integrated by `fs/binfmt_elf.c`, coredump generation, architecture ELF support, and GNU property consumers such as control-flow-protection handlers.

## Risks
Defaults are conservative but may hide missing architecture support. GNU property parsing is internal until UAPI stabilizes, so layout assumptions must remain aligned with ELF note parsing.

## Test/Build Signals
Signals include 32/64-bit ELF exec tests, coredump note tests, architecture GNU property parsing, executable-stack personality checks, and builds with optional arch hooks disabled.
