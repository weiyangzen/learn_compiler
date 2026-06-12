# Research: sources/linux/arch/arm64/include/asm/efi.h

## Purpose
Defines the arm64 EFI runtime interface glue: mapping creation, runtime-call wrappers, private EFI page-table switching, stack tracking, flag save/restore, and cache maintenance helpers.

## Important APIs/Data Structures
- Functions and entry points: `efi_runtime_fixup_exception`, `efi_get_max_initrd_addr`, `efi_get_kimg_min_align`, `efi_set_pgd`, `efi_capsule_flush_cache_range`, `efi_init`, `efi_create_mapping`, `efi_set_mapping_permissions`, ....
- Important macros/constants: `_ASM_EFI_H`, `efi_init`, `arch_efi_call_virt`, `current_in_efi`, `ARCH_EFI_IRQ_FLAGS_MASK`, `arch_efi_save_flags`, `arch_efi_restore_flags`, `EFI_KIMG_ALIGN`, `EFI_ALLOC_ALIGN`, `EFI_ALLOC_LIMIT`.

## Control Flow
The header documents a two-stage runtime-virtual-mapping flow and provides helpers around it: save DAIF flags, switch page tables, detect execution on the EFI runtime stack, and flush caches for capsules or runtime text. Alignment helpers also steer where the kernel image and initrd may be placed under EFI boot.

## Dependencies
- Direct header dependencies: `<asm/boot.h>`, `<asm/cpufeature.h>`, `<asm/fpsimd.h>`, `<asm/io.h>`, `<asm/memory.h>`, `<asm/mmu_context.h>`, `<asm/neon.h>`, `<asm/ptrace.h>`, ....
- Configuration gates visible in this file: `CONFIG_EFI`.

## Integration Points
Connects EFI stub code, MM context switching, cache maintenance, pointer-auth/FP state management, and runtime-services invocation.

## Risks
EFI runtime calls run in a fragile environment with firmware-controlled code. Broken mappings or flag handling can crash the system after boot rather than during obvious early bring-up.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_EFI`, so meaningful coverage depends on building the relevant arm64 configurations.
