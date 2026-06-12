# Research: sources/linux/arch/loongarch/kernel/machine_kexec.c

## Purpose
Implements LoongArch machine-specific `kexec` and crash-kexec sequencing: staging relocation code, collecting firmware handoff parameters, quiescing CPUs, and jumping into the next kernel.

## Important APIs/data structures
- `machine_kexec_prepare()`, `machine_kexec()`, `machine_shutdown()`, and `machine_crash_shutdown()` are the core architecture hooks used by generic kexec.
- `reboot_code_buffer` holds a copied instance of `relocate_new_kernel`.
- `cpus_in_crash` and `kexec_ready_to_reboot` coordinate crash and reboot synchronization across CPUs.
- Firmware handoff values are cached in `efi_boot`, `cmdline_ptr`, `systable_ptr`, `start_addr`, and `first_ind_entry`.

## Control flow
- Prepare phase records firmware arguments, finds or copies the kernel command line, assigns the control code page, copies `relocate_new_kernel` into a safe 1 MiB area, and computes the relocated `kexec_smp_wait` address for secondary CPUs.
- `machine_shutdown()` ensures even offline possible CPUs are brought up so they can be redirected into shutdown code, then sends the shutdown callback to secondaries.
- `machine_kexec()` rewrites the generic page list from physical to directly accessible virtual addresses, marks the boot CPU offline, disables interrupts, flushes caches, releases secondaries via `kexec_ready_to_reboot`, and enters `kexec_reboot()`.
- Crash flow saves the crashing CPU state, broadcasts stop IPIs, waits for peers to save their state, masks interrupts, and leaves the system ready for the dump kernel.

## Dependencies
- Generic kexec/crashdump infrastructure from `<linux/kexec.h>` and `<linux/crash_dump.h>`.
- The relocation stub and secondary wait loop from `relocate_kernel.S`.
- CPU online/offline state, SMP call helpers, cache flush routines, and firmware boot parameters from `bootinfo`.

## Integration points
- Interacts with `machine_kexec_file.c` through `kimage->arch.cmdline_ptr` for file-based loads.
- Relies on `machine_kexec_mask_interrupts()` supplied elsewhere in the kexec stack.
- Crash dump tooling depends on correct `crash_save_cpu()` sequencing and final online-state visibility.

## Risks
- Command-line discovery for non-file mode scans kimage segments heuristically for `"kexec"`, so malformed images can fail late.
- CPU synchronization bugs can strand secondaries before the jump or lose crash state.
- The control-code area and copied relocation stub must remain in a safe identity-accessible region.

## Test/build signals
- Compiled when LoongArch kexec support is enabled.
- Runtime signals include successful `kexec -e`, correct crash kernel handoff, and expected `pr_notice` diagnostics before reboot.
- SMP correctness is observable through secondaries entering `kexec_smp_wait` and not taking stray IPIs.
