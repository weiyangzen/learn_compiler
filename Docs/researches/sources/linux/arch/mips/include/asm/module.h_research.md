# Research: sources/linux/arch/mips/include/asm/module.h

## Purpose
This header defines MIPS-specific module loader metadata, relocation record aliases, and exception-table support for loadable kernel modules.

## Important APIs/data structures
- `struct mod_arch_specific`: carries DBE exception-table list boundaries and a pending `r_mips_hi16_list`.
- MIPS ELF relocation structures `Elf64_Mips_Rel` and `Elf64_Mips_Rela`.
- Width-dependent typedef aliases and macros for `Elf_*`, `Elf_Mips_Rel[a]`, `ELF_R_TYPE`, `ELF_R_SYM`, `ELF_MIPS_R_SYM`, and `ELF_MIPS_R_TYPE`.
- `search_module_dbetables(unsigned long addr)`: real declaration or stub depending on `CONFIG_MODULES`.

## Control flow
1. Module loader code populates `mod_arch_specific` while processing MIPS relocations and DBE tables.
2. Runtime exception handling can call `search_module_dbetables()` to locate module-provided DBE fixups.
3. ELF width aliases switch behavior at compile time for 32-bit versus 64-bit kernels.

## Dependencies
- Includes `<linux/list.h>`, `<linux/elf.h>`, and `<asm/extable.h>`.
- Depends on a `struct mips_hi16` declaration elsewhere in module-relocation code.

## Integration points
- MIPS module relocation/linking path.
- DBE exception recovery for module text/data accesses.

## Risks
- Relocation handling is architecture-specific and easy to get subtly wrong, especially with the multi-field MIPS64 relocation format.
- Width-dependent aliases mean mixed assumptions about 32-bit versus 64-bit modules would be catastrophic.

## Test/build signals
- Build signal is correct compilation of module loader code in both 32-bit and 64-bit configurations.
- Runtime signals include successful module relocation/loading and proper DBE exception lookup for module code.
