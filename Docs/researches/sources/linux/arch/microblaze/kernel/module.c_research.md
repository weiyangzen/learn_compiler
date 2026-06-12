# Research: sources/linux/arch/microblaze/kernel/module.c

## Purpose
Implements MicroBlaze ELF relocation handling and final cache maintenance for loadable kernel modules.

## Important APIs/Data Structures
Provides `apply_relocate_add()` and `module_finalize()`. It handles `Elf32_Rela`, `Elf32_Sym`, and relocation types such as `R_MICROBLAZE_32`, `R_MICROBLAZE_64`, and `R_MICROBLAZE_64_PCREL`.

## Control Flow
`apply_relocate_add()` iterates relocation entries in the given section, computes the target location and symbol-plus-addend value, then patches either a full word or split-immediate pair depending on relocation type. PC-relative 64-bit relocations subtract `location + 4`. Unknown relocation types are rejected with `-ENOEXEC`. `module_finalize()` just flushes D-cache after relocation.

## Dependencies
Depends on generic module loader ELF structures and the cacheflush backend.

## Integration Points
Invoked by the generic module loader when loading MicroBlaze modules.

## Risks
The file documents MicroBlaze-specific split relocation encoding, so relocation mistakes are easy to make and would produce bad branch/immediate fixups. Only a limited relocation set is supported.

## Test/Build Signals
Runtime signals include relocation debug logs and an explicit unknown-relocation error path. Module loading success is the practical validation.
