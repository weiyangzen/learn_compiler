# Research: sources/linux/arch/loongarch/include/asm/elf.h

## Purpose
Defines the LoongArch-side contract for LoongArch ELF ABI contract. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: EF_LOONGARCH_ABI_LP64_SOFT_FLOAT, EF_LOONGARCH_ABI_LP64_SINGLE_FLOAT, EF_LOONGARCH_ABI_LP64_DOUBLE_FLOAT, EF_LOONGARCH_ABI_ILP32_SOFT_FLOAT, EF_LOONGARCH_ABI_ILP32_SINGLE_FLOAT, EF_LOONGARCH_ABI_ILP32_DOUBLE_FLOAT, R_LARCH_NONE, R_LARCH_32, R_LARCH_64, R_LARCH_RELATIVE
- structs: elfhdr, linux_binprm, arch_elf_state
- typedefs/aliases: elf_greg_t, elf_fpreg_t, __res
- functions/hooks: loongarch_dump_regs32, loongarch_dump_regs64, clear_thread_flag, NEW_AUX_ENT, arch_setup_additional_pages, arch_elf_pt_proc, arch_check_elf

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as loongarch_dump_regs32, loongarch_dump_regs64, clear_thread_flag, NEW_AUX_ENT, arch_setup_additional_pages, arch_elf_pt_proc. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/auxvec.h>, <linux/fs.h>, <uapi/linux/elf.h>, <asm/current.h>, <asm/vdso.h>, <asm/hwcap.h>
- configuration toggles referenced directly: CONFIG_32BIT, CONFIG_64BIT
- externally provided symbols: elf_hwcap, __elf_platform, arch_setup_additional_pages, arch_elf_pt_proc, arch_check_elf

## Integration Points
Integrated by the loader and toolchain-facing kernel subsystems: ELF binary loading, module relocation, unwinding metadata, and architecture-specific linker output all consume this contract.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Signals come from successful kernel/module linking, ELF binary launch on LoongArch, module load/unload, and unwind metadata generation without relocation errors.
