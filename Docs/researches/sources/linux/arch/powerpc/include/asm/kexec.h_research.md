# Research: sources/linux/arch/powerpc/include/asm/kexec.h

## Purpose
Defines the PowerPC kexec and crash-kexec architecture interface, including memory limits, image metadata, purgatory setup hooks, crash-handling callbacks, and hotplug-aware crash support.

## Important APIs/Data Structures
- Memory-limit and architecture constants: `KEXEC_*_MEMORY_LIMIT`, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`, and `KEXEC_STATE_*`.
- `typedef crash_shutdown_t` standardizes crash-shutdown callbacks.
- `struct kimage_arch` stores exclude ranges, backup-region state, and FDT pointer for file or crash loads.
- Exported APIs cover normal kexec (`default_machine_kexec`, `relocate_new_kernel`, `kexec_copy_flush`), file-based loading (`setup_purgatory`, `arch_kexec_kernel_image_probe`, `setup_new_fdt_ppc64`), crash-reservation (`arch_reserve_crashkernel`, `kdump_cma_reserve`), and crash runtime (`crash_send_ipi`, `default_machine_crash_shutdown`, `crash_kexec_secondary`, `is_kdump_kernel`, `update_cpus_node`).

## Control Flow
- Build-time configuration selects different address limits for FSL BookE/44x vs general PPC, and different control-buffer limits for PPC32 vs PPC64.
- Standard kexec loads prepare a `kimage`, possibly a purgatory image, then relocate into the new kernel.
- Crash flows reserve crashkernel memory, snapshot registers with `crash_setup_regs()`, quiesce secondary CPUs, and transition through crash-specific shutdown handlers.
- Optional crash hotplug hooks update image metadata and elfcorehdr handling when CPU/memory topology changes.

## Dependencies
- Depends on `asm/reg.h`, generic kexec core structures, crash memory-range structures, optional PPC64-specific kexec helpers, and crash-dump configuration.

## Integration Points
- Kexec core, crash dump, FDT rewrite code, SMP stop paths, and PPC64 Book3S-specific kexec code all rely on this interface.

## Risks
- This code governs reboot into arbitrary kernels and crash recovery, so memory-range and register-state correctness are critical.
- Configuration branching is extensive, increasing the chance of platform-specific regressions.
- Crash paths execute under severe system distress, reducing observability when things go wrong.

## Test/Build Signals
- Compile-time coverage is broad across `CONFIG_KEXEC_CORE`, `CONFIG_KEXEC_FILE`, `CONFIG_CRASH_DUMP`, `CONFIG_CRASH_HOTPLUG`, and PPC64 subconfigs.
- Runtime validation needs normal kexec reboot, crash-kexec entry, hotplug-updated crash images, and FDT/purgatory handling.
