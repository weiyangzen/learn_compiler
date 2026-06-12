# Research: sources/linux/arch/arm/kernel/machine_kexec.c

## Purpose
Implements ARM machine-specific kexec and kdump transition logic, including image preparation, crash CPU stop, and final relocation handoff.

## Important APIs/Data Structures
Exports `machine_kexec_prepare`, `machine_kexec_cleanup`, `crash_smp_send_stop`, `machine_crash_shutdown`, and `machine_kexec`. Uses `struct kimage`, `kexec_segment`, `kexec_relocate_data`, per-CPU `call_single_data_t`, and `waiting_for_crash_ipi`.

## Control Flow
Prepare computes the default `r2` boot-parameter pointer, validates SMP/hotplug requirements, checks each image segment lies in memory, and detects a DTB by header magic to override `kernel_r2`. Crash handling sends asynchronous stop callbacks to other CPUs, waits up to one second for them to quiesce, saves CPU state, and masks interrupts. Final `machine_kexec()` copies the relocation stub into the control page, fills `kexec_relocate_data`, converts the entry point to an identity-mapped physical address, and jumps via `soft_restart()`.

## Dependencies
Depends on generic kexec core, memblock validation, SMP helpers, cache flush support, identity mapping helpers, and the out-of-line relocation stub.

## Integration Points
This is the ARM-specific tail of both ordinary kexec and crashdump boot. It links image metadata from kexec core to the low-level restart path and boot protocol registers.

## Risks
Failures here occur at reboot/crash time and can leave the machine hung instead of transferring to the new kernel. SMP shutdown assumptions are especially critical.

## Test/Build Signals
Successful `kexec -e` and kdump boot are the main runtime signals. Warnings report CPUs that ignore crash-stop IPIs.
