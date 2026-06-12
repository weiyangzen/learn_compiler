# Research: sources/linux/arch/mips/kernel/crash.c

## Purpose
Implements MIPS crash-shutdown support for kexec/kdump, coordinating CPU state capture and stopping secondary CPUs before rebooting into the crash kernel.

## Important APIs/Data Structures
Important functions are `crash_smp_send_stop`, `default_machine_crash_shutdown`, and internal helpers `crash_shutdown_secondary` and `crash_kexec_prepare_cpus`, plus the `crashing_cpu`/`cpus_in_crash` tracking state.

## Control Flow
On crash, the current CPU disables interrupts, saves its register state, and sends an SMP function call to other CPUs. Secondaries save their crash state, mark themselves offline, spin until `kexec_ready_to_reboot`, and then enter `kexec_reboot()`. The panic CPU waits up to 10 seconds for the others before proceeding.

## Dependencies
Depends on kexec/crash-dump infrastructure, SMP IPIs, IRQ/register capture helpers, scheduler stack helpers, and the weak `_crash_smp_send_stop` platform hook.

## Integration Points
Integrated into generic panic/kexec handling via the architecture `default_machine_crash_shutdown` and `crash_smp_send_stop` overrides.

## Risks
Crash paths run in a compromised system state. Waiting for secondaries, relying on last interrupt regs, and manipulating online CPU state can all fail partially, so robustness matters more than elegance here.

## Test/Build Signals
Build signal is inclusion under `CONFIG_KEXEC_CORE`. Runtime evidence comes from successful kdump capture and complete CPU-note collection after panic-induced crash kernel boots.
