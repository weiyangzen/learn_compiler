# Research: sources/linux/arch/arm64/kernel/machine_kexec.c

## Purpose
Implements the arm64 machine-level kexec and crash-kexec execution path, including relocation stub preparation, TTBR copies, image flushing, final reboot jump, and crash-memory helpers.

## Important APIs/Data Structures
Important functions are `machine_kexec_prepare()`, `machine_kexec_post_load()`, `machine_kexec()`, `machine_crash_shutdown()`, `crash_prepare_suspend()`, `crash_post_resume()`, `crash_is_nosave()`, and `crash_free_reserved_phys_range()`. Arch-private kimage fields such as `kern_reloc`, `ttbr0`, `ttbr1`, `el2_vectors`, `t0sz`, and `dtb_mem` are populated here.

## Control Flow
Preparation rejects non-crash kexec when CPUs are already stuck in kernel. Post-load allocates a copied linear map, optional copied EL2 vectors for nVHE, a relocator code page, and the TTBR0 idmap needed to execute that relocator with the MMU context it expects; it then flushes the copied code to PoC/PoU. `machine_kexec()` disables interrupts, verifies that only the expected CPUs remain, and either jumps through `cpu_soft_restart()` (purgatory path) or switches TTBR0 and branches to the relocation stub. Crash shutdown saves the crashing CPU state and stops others before invoking the normal kexec path.

## Dependencies
Depends on translation-table copy helpers, cache maintenance, CPU idmap installation, SMP/crash stop helpers, hibernation/crashkernel interaction, and the relocation stub symbols assembled elsewhere.

## Integration Points
This file is the architecture handoff from generic kexec into an executable arm64 transition. It also exposes helpers that hibernation uses to temporarily unprotect crashkernel memory and to mark crash-reserved pages as nosave.

## Risks
This path runs with interrupts masked while tearing down the running kernel. TTBR copies, relocator placement, and optional EL2 vector handling must all match the current virtualization mode. Crash paths are allowed to be best-effort, but stale CPUs or bad cache flushes make kdump unreliable.

## Test/Build Signals
Runtime signals include refusal when CPUs are stuck, `Bye!` before the final jump, warnings when crash CPUs may be stale, and debug dumps from `kexec_image_info()`. Build signals are the arch-private kimage fields and crash/hibernation conditional helpers.
