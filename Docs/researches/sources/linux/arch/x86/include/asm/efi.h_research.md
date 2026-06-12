# Research: sources/linux/arch/x86/include/asm/efi.h

## Purpose
Provides the x86 EFI runtime and thunking interface, including calling-convention helpers, mixed-mode support, page-table setup hooks, and runtime mapping utilities.

## Important APIs/Data Structures
Key callable interfaces: `efi_sync_low_kernel_mappings`, `efi_delete_dummy_variable`, `efi_crash_gracefully_on_page_fault`, `efi_unmap_boot_services`, `arch_efi_call_virt_setup`, `arch_efi_call_virt_teardown`, `__efi64_thunk`, `parse_efi_setup`, `efi_thunk_runtime_setup`, `efi_set_virtual_address_map`. Important types or enums: `pt_regs`, `efi_memory_map_data`, `range`, `efi_memory_map`, `efi_mem_range`, `efi_secureboot_mode`. Notable macros/constants: `_ASM_X86_EFI_H`, `EFI32_LOADER_SIGNATURE`, `EFI64_LOADER_SIGNATURE`, `ARCH_EFI_IRQ_FLAGS_MASK`, `EFI_UNACCEPTED_UNIT_SIZE`, `__efi_nargs`, `__efi_nargs_`, `__efi_nargs__`, `__efi_arg_sentinel`, `__efi_nargs_check`, `__efi_nargs_check_`, `__efi_nargs_check__`.

## Control Flow
The header first constrains variadic EFI thunk calls, then exposes setup/teardown entry points for runtime mappings, FPU state handling, mixed-mode argument translation, and virtual-call dispatch.

## Dependencies
Direct dependencies are `asm/fpu/api.h`, `asm/processor-flags.h`, `asm/tlb.h`, `asm/nospec-branch.h`, `asm/mmu_context.h`, `asm/ibt.h`, `linux/build_bug.h`, `linux/kernel.h`, `linux/pgtable.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs EFI boot and runtime service support includes this header and then calls or expands the exported names directly.

## Risks
EFI code crosses firmware and kernel execution domains. Calling convention mistakes, wrong mapping lifetimes, or mixed-mode truncation bugs can break boot or runtime services catastrophically.

## Test/Build Signals
Relevant signals are compile-time coupling to 9 include(s), 17 declared or inline API surface(s), 55 macro/constant definition(s), header size of about 432 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
