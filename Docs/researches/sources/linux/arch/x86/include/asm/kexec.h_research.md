# Research: sources/linux/arch/x86/include/asm/kexec.h

## Purpose
Defines x86 kexec and crash-kexec architectural limits, register-capture helpers, relocation function signatures, architecture-private kimage state, and 64-bit crash/hotplug hooks.

## Important APIs/Data Structures
- Exported or inline routines: `arch_kexec_pre_free_pages`, `arch_kexec_protect_crashkres`, `arch_kexec_unprotect_crashkres`, `arch_kimage_file_post_load_cleanup`, `kdump_nmi_shootdown_cpus`, `arch_crash_handle_hotplug_event`, `arch_crash_hotplug_support`, `arch_crash_get_elfcorehdr_size`
- Key data structures: structs `kimage`, `pt_regs`, `kimage_arch`, `kexec_entry64_regs`, `purgatory_info`.
- Important macros/constants: `_ASM_X86_KEXEC_H`, `RELOC_KERNEL_PRESERVE_CONTEXT`, `RELOC_KERNEL_CACHE_INCOHERENT`, `ARCH_HAS_KIMAGE_ARCH`, `arch_kexec_post_alloc_pages`, `arch_kexec_pre_free_pages`, `arch_kexec_protect_crashkres`, `arch_kexec_unprotect_crashkres`, `arch_kexec_apply_relocations_add`, `arch_kimage_file_post_load_cleanup`, `arch_crash_handle_hotplug_event`, `arch_crash_hotplug_support` (plus 1 more in the file)

## Control Flow
Crash paths snapshot current registers with `crash_setup_regs()`, kexec code uses the architecture limits and `struct kimage_arch` for transition page tables, and file-based loaders optionally invoke relocation and cleanup hooks declared here.

## Dependencies
- Direct includes: `<linux/bits.h>`, `<linux/string.h>`, `<linux/kernel.h>`, `<asm/asm.h>`, `<asm/page.h>`, `<asm/ptrace.h>`.
- Build signal from the file itself: approximately 237 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Central to normal kexec, panic/crash capture, kexec-file relocation processing, and crash hotplug handling on x86.

## Risks
This code bridges a live kernel into a new kernel image. Errors in register capture, page-table scaffolding, or relocation contracts can break reboot, crash capture, or secure file-based loading.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
