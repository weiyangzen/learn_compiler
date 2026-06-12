# Research: sources/linux/arch/powerpc/include/asm/smp.h

## Purpose
Central SMP contract for PowerPC CPU bring-up, IPIs, topology masks, hotplug hooks, and per-platform SMP operations. The header comment frames it as smp.h: PowerPC-specific SMP code Original was a copy of sparc smp.h.  Now heavily modified for PPC.

## Important APIs/Data Structures
Key callable entry points include `cpu_to_chip_id`, `DECLARE_PER_CPU`, `void`, `int`, `start_secondary`, `smp_send_nmi_ipi`, `smp_send_safe_nmi_ipi`, `smp_send_debugger_break`. Important data structures or enums include `smp_ops_t`. Important compile-time constants/macros include `_ASM_POWERPC_SMP_H`, `generic_set_cpu_up`, `raw_smp_processor_id`, `hard_smp_processor_id`, `cpu_smt_mask`, `PPC_MSG_CALL_FUNCTION`, `PPC_MSG_RESCHEDULE`, `PPC_MSG_TICK_BROADCAST`. Its direct include surface ties it to `linux/threads.h`, `linux/cpumask.h`, `linux/kernel.h`, `linux/irqreturn.h`, `asm/paca.h`, `asm/percpu.h`.

## Control Flow
These declarations sit on hot control-flow paths. Boot or scheduler code sets up per-CPU state first, then helpers such as `cpu_to_chip_id`, `DECLARE_PER_CPU`, `void`, `int`, `start_secondary`, `smp_send_nmi_ipi` participate in secondary CPU bring-up, context switching, topology queries, and low-level thread flag handling.

## Dependencies
Direct include dependencies are `linux/threads.h`, `linux/cpumask.h`, `linux/kernel.h`, `linux/irqreturn.h`, `asm/paca.h`, `asm/percpu.h`. Conditional compilation is visibly shaped by `CONFIG_PPC64`, `CONFIG_SMP`, `CONFIG_PPC_SMP_MUXED_IPI`, `CONFIG_HOTPLUG_CPU`, `CONFIG_SCHED_SMT`, `CONFIG_NMI_IPI`, `CONFIG_KEXEC_CORE`.

## Integration Points
This header plugs into scheduler, hotplug, interrupt, and boot code that must agree on CPU numbering, topology masks, low-level thread flags, and how lazy architectural state is saved or restored.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC64`, `CONFIG_SMP`, `CONFIG_PPC_SMP_MUXED_IPI`, `CONFIG_HOTPLUG_CPU`, `CONFIG_SCHED_SMT`, `CONFIG_NMI_IPI`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `cpu_to_chip_id`, `DECLARE_PER_CPU`, `void`, `int`.
