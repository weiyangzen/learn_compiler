# Research: sources/linux/arch/riscv/include/asm/efi.h

## Purpose
This header provides EFI and early mapping for the RISC-V Linux port, with its visible interface centered on `efi_get_max_initrd_addr`, `efi_get_kimg_min_align`, `efi_init`, `efi_create_mapping`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `efi_get_max_initrd_addr`, `efi_get_kimg_min_align`, `efi_init`, `efi_create_mapping`, `efi_set_mapping_permissions`, `arch_efi_call_virt_setup`, `arch_efi_call_virt_teardown`, `stext_offset`, `efi_icache_sync`.
- Important data shapes include structs `struct mm_struct`.
- Notable macros/constants: `_ASM_EFI_H`, `efi_init`, `ARCH_EFI_IRQ_FLAGS_MASK`, `EFI_KIMG_PREFERRED_ADDRESS`.

## Control Flow
This file exposes behavior through helpers such as `efi_get_max_initrd_addr`, `efi_get_kimg_min_align`, `efi_init`, `efi_create_mapping`, `efi_set_mapping_permissions`, `arch_efi_call_virt_setup`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_EFI_H, ifdef  CONFIG_EFI.

## Dependencies
- Direct includes: `asm/csr.h`, `asm/io.h`, `asm/mmu_context.h`, `asm/ptrace.h`, `asm/tlbflush.h`, `asm/pgalloc.h`.
- Important build-time gates: `CONFIG_EFI`.

## Integration Points
Integration happens through callers of `efi_get_max_initrd_addr`, `efi_get_kimg_min_align`, `efi_init`, `efi_create_mapping`, `efi_set_mapping_permissions`; neighbor headers such as `asm/csr.h`, `asm/io.h`, `asm/mmu_context.h`, `asm/ptrace.h`, `asm/tlbflush.h`; type contracts like `struct mm_struct`. In practice this places the file inside the RISC-V EFI and early mapping layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_EFI`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `efi_get_max_initrd_addr`, `efi_get_kimg_min_align`, `efi_init`, `efi_create_mapping`, `efi_set_mapping_permissions`, `arch_efi_call_virt_setup`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
