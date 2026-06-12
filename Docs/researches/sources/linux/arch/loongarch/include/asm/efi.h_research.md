# Research: sources/linux/arch/loongarch/include/asm/efi.h

## Purpose
Defines the LoongArch-side contract for LoongArch EFI boot/runtime glue. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: ARCH_EFI_IRQ_FLAGS_MASK, arch_efi_call_virt_setup, arch_efi_call_virt_teardown, EFI_ALLOC_ALIGN, EFI_RT_VIRTUAL_OFFSET, EFI_KIMG_PREFERRED_ADDRESS
- functions/hooks: efi_get_max_initrd_addr, efi_get_kimg_min_align, efi_init, efi_runtime_init, efifb_setup_from_dmi

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as efi_get_max_initrd_addr, efi_get_kimg_min_align, efi_init, efi_runtime_init, efifb_setup_from_dmi. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/efi.h>

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
These interfaces describe platform or firmware contracts. If the data layout drifts from what boot firmware or platform code expects, failures usually appear very early and are difficult to recover from.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
