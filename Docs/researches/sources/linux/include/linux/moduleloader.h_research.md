# Research: sources/linux/include/linux/moduleloader.h

## Purpose
`moduleloader.h` declares the architecture hooks required by the generic module loader to validate ELF files, arrange sections, apply relocations, finalize modules, and clean up architecture state.

## Important APIs/Data Structures
Key hooks include `module_elf_check_arch()`, `module_frob_arch_sections()`, `arch_mod_section_prepend()`, `module_init_section()`, `module_exit_section()`, `module_init_layout_section()`, `apply_relocate()`, `apply_relocate_add()`, livepatch `clear_relocate_add()`, `module_finalize()`, `flush_module_init_free_work()`, `module_arch_cleanup()`, and `module_arch_freeing_init()`.

## Control Flow
The generic loader parses ELF, asks the architecture to validate and adjust sections, applies either REL or RELA relocations depending on configuration, finalizes architecture state before execution, then later frees init memory and runs cleanup hooks on unload.

## Dependencies
It depends on `module.h` and ELF definitions. REL/RELA support is selected by architecture configuration, with stubs returning `-ENOEXEC` for unsupported relocation formats.

## Integration Points
Implemented by architecture module code and called by the generic loader, livepatch relocation handling, and module init-memory cleanup work.

## Risks
At least one relocation format must be implemented for loadable modules to work. Incorrect section classification can retain discardable code or free live code. Architecture relocation sanity checks affect livepatch reload behavior.

## Test/Build Signals
Build signals include architecture module builds with `CONFIG_MODULES_USE_ELF_REL` or `CONFIG_MODULES_USE_ELF_RELA`. Runtime signals include successful module load/unload, relocation of text/data/percpu symbols, livepatch reload tests, and init memory freeing.
