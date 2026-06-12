# Research: sources/linux/arch/s390/kernel/machine_kexec.c

## Purpose
Implements the runtime execution side of s390 kexec and kdump, including crash-reservation protection, dump status collection, system reset sequencing, and the final handoff to relocation/purgatory code on the IPL CPU.

## Important APIs/Data Structures
- Crash path helpers: `__do_machine_kdump()`, `__machine_kdump()`, and `kdump_csum_valid()`.
- Reservation management: `crash_free_reserved_phys_range()`, `arch_kexec_protect_crashkres()`, `arch_kexec_unprotect_crashkres()`.
- Image lifecycle hooks: `machine_kexec_prepare()`, `machine_kexec_cleanup()`, `machine_shutdown()`, `machine_crash_shutdown()`, `machine_kexec()`.
- Normal kexec handoff: `__do_machine_kexec()` and `__machine_kexec()`.
- External relocation blob symbols: `relocate_kernel[]` and `relocate_kernel_len`.

## Control Flow
- `machine_kexec_prepare()` either validates crash-kernel preconditions or copies the relocation stub into the image’s control-code page for a normal kexec image.
- `machine_kexec()` optionally verifies purgatory checksums for crash images, disables tracing, stops other CPUs, and runs `__machine_kexec()` on the IPL CPU.
- `__machine_kexec()` disables pfault/tracing/debug locks, then chooses crash or normal flow.
- Crash flow logs LGR info, stores status for all CPUs, saves vector/guarded-storage state into the machine-check save area, and tail-calls `store_status()` so the dump backchain includes the intended frames before resetting and jumping through purgatory.
- Normal flow resets the machine, then invokes the copied relocation stub with the control-code page, image entry list, target start address, and DIAG308 subcode flags.
- `machine_crash_shutdown()` persists the chosen reIPL block into OS-info for later crash-kernel consumption.

## Dependencies
- Depends on SMP stop/store-status infrastructure, crash dump memory reservation, guarded-storage and vector save helpers, DIAG308 reset behavior, SCLP IPL capability bits, and OS-info persistence.
- Works closely with `ipl.c`, `lgr.c`, and `machine_kexec_file.c`.

## Integration Points
- Generic kexec core calls the prepare/cleanup/execute hooks in this file.
- Crash dump infrastructure depends on the reservation protection and freeing helpers.
- The relocation stub copied here is architecture assembly/data built elsewhere.

## Risks
- Crash flow runs in extremely constrained circumstances; ordering mistakes around reset, prefix handling, or save-area copying would destroy dump fidelity.
- The code assumes the purgatory checksum gate is trustworthy before attempting crash-kexec.
- Reservation protection toggles kernel page permissions on the crash area; mistakes here can expose writable crash memory or block legitimate setup.

## Test/Build Signals
- Runtime validation comes from successful normal kexec, successful crash dump capture, and correct crash reservation handling.
- There are no local tests; most failures appear only during reboot/crash transitions and are expensive to reproduce.
