# Research: sources/linux/arch/arm/include/asm/efi.h

## Purpose
Defines the ARM-facing interface used by the efi subsystem in low-level execution paths.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `efi_init`, `arm_efi_init`, `efi_create_mapping`, `efi_set_mapping_permissions`, `efi_set_pgd`, `efi_virtmap_unload`, `efi_get_max_initrd_addr`, `efi_capsule_flush_cache_range`.
- Important data structures include structs `efi_arm_entry_state`.
- Notable macros or constants include `__ASM_ARM_EFI_H`, `arch_efi_call_virt_setup`, `arch_efi_call_virt_teardown`, `arch_efi_call_virt`, `ARCH_EFI_IRQ_FLAGS_MASK`, `arm_efi_init`, `MAX_UNCOMP_KERNEL_SIZE`, `EFI_PHYS_ALIGN`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_EFI`, `CONFIG_CPU_TTBR0_PAN`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `efi_init`, `arm_efi_init`, `efi_create_mapping`, `efi_set_mapping_permissions`, and 4 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `asm/cacheflush.h`, `asm/cachetype.h`, `asm/early_ioremap.h`, `asm/fixmap.h`, `asm/highmem.h`, `asm/mach/map.h`, `asm/mmu_context.h`, `asm/ptrace.h`, and 1 more.
- Struct-level dependencies visible here include `efi_arm_entry_state`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_EFI`, `CONFIG_CPU_TTBR0_PAN`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `efi_init`, `arm_efi_init`, `efi_create_mapping`, `efi_set_mapping_permissions`, `efi_set_pgd`, `efi_virtmap_unload`, `efi_get_max_initrd_addr`, `efi_capsule_flush_cache_range`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- Header guard `__ASM_ARM_EFI_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 2 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
