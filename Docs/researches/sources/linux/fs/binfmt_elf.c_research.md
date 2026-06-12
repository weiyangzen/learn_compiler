# Research: sources/linux/fs/binfmt_elf.c

## Purpose
This file implements the Linux ELF binary format loader and, when configured, ELF core dump generation. It validates ELF headers, maps executable and interpreter segments, builds the initial user stack and auxiliary vector, starts the new program, and emits process state in ELF core files.

## Important APIs/Data Structures
The registered format is `static struct linux_binfmt elf_format`, with `load_elf_binary` and optional `elf_core_dump`. Major helpers include `create_elf_tables`, `elf_map`, `elf_load`, `load_elf_phdrs`, `load_elf_interp`, `parse_elf_properties`, `make_prot`, and coredump helpers around `struct memelfnote`, `struct elf_thread_core_info`, and `struct elf_note_info`.

## Control Flow
Exec loading starts by validating magic, type, architecture, FDPIC exclusion, mmap capability, and program headers. It locates `PT_INTERP`, opens and validates the interpreter, processes `PT_GNU_STACK`, architecture-specific program headers, and GNU properties, then calls `begin_new_exec`. Loadable segments are mapped with special handling for ET_EXEC, PIE ET_DYN with interpreter, static PIE/loaders, ASLR, requested alignment, BSS zeroing, and brk placement. The interpreter is then mapped if present, auxiliary tables are copied to the user stack, mm layout fields are populated, arch setup hooks run, and `START_THREAD` transfers control.

## Dependencies
It depends on the exec/binfmt framework, mm and mmap APIs, ELF architecture hooks, security and credential state, randomization helpers, rseq auxv definitions, user-copy helpers, and optional coredump/regset infrastructure.

## Integration Points
`core_initcall(init_elf_binfmt)` registers ELF loading globally. Architecture code integrates through macros and hooks such as `elf_check_arch`, `arch_elf_pt_proc`, `arch_check_elf`, `arch_parse_elf_property`, `arch_elf_adjust_prot`, `SET_PERSONALITY2`, `ELF_PLAT_INIT`, and `START_THREAD`. Core dumping integrates with `coredump_params`, VMA metadata, regsets, and extra arch note/data hooks.

## Risks
The loader is security critical. Risks include integer overflow in segment size calculations, mapping collisions, incorrect BSS zeroing, malformed interpreter paths, bad property-note parsing, auxv stack corruption, and ASLR/brk collisions. Coredump risks include note-size growth, file path expansion, extended program-header numbering, and register data allocation failures.

## Test/Build Signals
Build signals include architecture hook compatibility and optional KUnit inclusion under `CONFIG_BINFMT_ELF_KUNIT_TEST`. Runtime signals include successful execution of ET_EXEC, PIE, static PIE, and dynamically linked binaries; rejection of malformed headers; correct `/proc` auxv entries; coredumps readable by ELF tools; and ASLR/brk layouts matching architecture expectations.
