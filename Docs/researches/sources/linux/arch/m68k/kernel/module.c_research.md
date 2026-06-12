# Research: sources/linux/arch/m68k/kernel/module.c

## Purpose
This file handles m68k-specific ELF relocation and post-load fixups for kernel modules.

## Important APIs/data structures
Key functions are `apply_relocate()`, `apply_relocate_add()`, `module_finalize()`, and `module_fixup()`. Important structures are `Elf32_Rel`, `Elf32_Rela`, `Elf32_Sym`, `Elf32_Shdr`, `struct module`, and `struct m68k_fixup_info`. Supported relocation types are `R_68K_32` and `R_68K_PC32`.

## Control flow
During module load, relocation helpers iterate relocation entries, resolve symbol values, patch target locations, and reject unknown relocation types with `-ENOEXEC`. `module_finalize()` then applies arch fixups. `module_fixup()` walks a linker-generated fixup range and rewrites embedded values such as `m68k_memoffset` or `m68k_virt_to_node_shift`.

## Dependencies
It depends on generic module loader and ELF support plus m68k-specific fixup metadata emitted into `.m68k_fixup` sections.

## Integration points
`head.S` and `relocate_kernel.S` show the same fixup mechanism style. Module arch state uses globals established during platform setup, especially on MMU systems where virtual/physical offset data matters.

## Risks
Only a narrow relocation set is accepted. Any new relocation emitted by toolchains or linker scripts would fail module loading. Wrong fixup application would silently corrupt module text/data.

## Test/build signals
`CONFIG_MODULES` gates most of the file. Build success requires ELF relocation constants and module arch fields to match. Runtime signal is successful module insertion on MMU m68k systems with correct relocated accesses.
