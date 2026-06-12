# Research: sources/linux/arch/x86/kernel/smp.c

## Purpose
Holds core x86 SMP interrupt and shutdown plumbing. It defines the architecture `smp_ops`, handles reschedule and call-function IPIs, and implements emergency stop/shutdown of other CPUs for reboot and kexec paths.

## Important APIs and Data Structures
- `smp_ops` exports the x86 SMP operations table used by common SMP and hotplug code.
- `native_stop_other_cpus()` is the coordinated shutdown routine.
- `sysvec_reboot`, `sysvec_reschedule_ipi`, `sysvec_call_function`, and `sysvec_call_function_single` are the key APIC vector handlers.
- `stopping_cpu` and `cpus_stop_mask` coordinate stop ownership and completion.

## Control Flow
During shutdown, `native_stop_other_cpus()` elects a single stopping CPU, wakes offline MWAIT CPUs for kexec if needed, broadcasts a reboot-vector IPI, waits for peers to report into the stop mask, and escalates to NMI-based shutdown if needed. Once peers are quiesced, it disables the local APIC and clears machine-check state. The vector handlers themselves are small wrappers: acknowledge APIC EOI, trace the vector entry/exit, bump irq statistics, and dispatch into generic scheduler or smp-call-function machinery.

## Dependencies
Depends on APIC/IPI infrastructure, interrupt entry macros, virtualization shutdown hooks, kexec support, machine-check state, and the generic SMP call-function framework.

## Integration Points
Used by reboot, crash dump, kexec, scheduler reschedule IPIs, and generic smp cross-call dispatch. `smp_ops` links this file with `smpboot.c`, cpu hotplug, and common kernel SMP code.

## Risks
CPU-stop logic runs in failure-sensitive paths where locks may already be held and interrupts may be partially disabled. Timeouts and NMI fallback show that this path is best-effort and racy by design. Incorrect vector handling or stop-mask accounting can deadlock reboot or leave CPUs executing stale code during kexec.

## Test/Build Signals
Signals include successful SMP boot, correct scheduler IPI behavior, clean reboot/kexec, and no hangs during CPU-stop operations. Build/runtime behavior depends on `CONFIG_SMP`, APIC support, and optionally `CONFIG_CRASH_DUMP`.
