# Research: sources/linux/arch/loongarch/include/asm/module.h

## Purpose
Defines the LoongArch-side contract for module relocation and PLT/GOT ABI. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: RELA_STACK_DEPTH
- structs: mod_section, mod_arch_specific, orc_entry, plt_entry, got_entry, plt_idx_entry
- functions/hooks: emit_got_entry, emit_plt_entry, emit_plt_idx_entry, get_plt_idx, module_emit_got_entry, module_emit_plt_entry

## Control Flow
Module relocation helpers synthesize GOT and PLT records from target addresses, choose short versus full-entry encodings, and return pointers into the section-backed tables that module loader code patches later.

## Dependencies
- includes: <asm/inst.h>, <asm/orc_types.h>, <asm-generic/module.h>
- configuration toggles referenced directly: CONFIG_UNWINDER_ORC, CONFIG_DYNAMIC_FTRACE, CONFIG_64BIT, CONFIG_32BIT

## Integration Points
Integrated by the loader and toolchain-facing kernel subsystems: ELF binary loading, module relocation, unwinding metadata, and architecture-specific linker output all consume this contract.

## Risks
Instruction encodings and patch sites are architecture-specific. A small constant or field error can turn a legitimate patch or trap into invalid control flow.

## Test/Build Signals
Signals come from successful kernel/module linking, ELF binary launch on LoongArch, module load/unload, and unwind metadata generation without relocation errors.
