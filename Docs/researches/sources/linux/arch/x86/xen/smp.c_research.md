# Research: sources/linux/arch/x86/xen/smp.c

## Purpose
Provides common Xen SMP glue for x86, wiring generic startup, IPI, CPU-hotplug, and per-CPU Xen state into the architecture SMP layer.

## Important APIs/Data Structures
- Key defined entry points: `xen_reschedule_interrupt`, `xen_smp_intr_free`, `xen_smp_intr_init`, `xen_smp_cpus_done`, `xen_smp_send_reschedule`, `__xen_send_IPI_mask`, `xen_smp_send_call_function_ipi`, `xen_smp_send_call_function_single_ipi`.
- Important local or referenced structures include `struct xen_common_irq`, `struct cpumask`.

## Control Flow
- The file is organized around these implementation entry points, generally in declaration order: `xen_reschedule_interrupt` -> `xen_smp_intr_free` -> `xen_smp_intr_init` -> `xen_smp_cpus_done` -> `xen_smp_send_reschedule` -> `__xen_send_IPI_mask` -> `xen_smp_send_call_function_ipi` -> `xen_smp_send_call_function_single_ipi`.
- Important downstream operations visible in the code include calls such as `DEFINE_PER_CPU`, `inc_irq_stat`, `scheduler_ipi`, `kfree`, `per_cpu`, `unbind_from_irqhandler`, `kasprintf`, `bind_ipi_to_irqhandler`, which shows where this file hands work off to lower layers or common kernel helpers.
- There is at least one `switch`-based dispatch path, indicating behavior forks on CPU type, configuration, or opcode/command classes.

## Dependencies
- Direct header dependencies: `linux/smp.h`, `linux/cpu.h`, `linux/slab.h`, `linux/cpumask.h`, `linux/percpu.h`, `xen/events.h`, `xen/hvc-console.h`, `xen-ops.h`.
- The file directly uses Xen hypervisor interfaces such as HYPERVISOR_sched_op.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_X86_64`.

## Integration Points
- Integration is centered on Xen shared headers and hypervisor ABI definitions, tying this file into the Xen guest support stack.
- Concrete function entry points in this file are the runtime integration surface for neighboring architecture code and generic kernel subsystems.

## Risks
- The implementation depends on Xen hypercall/shared-memory contracts; mismatched expectations can fail at runtime even when compilation succeeds.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so integration risk is partly in build-time selection rather than local logic.
- Concurrency and interrupt-context assumptions matter here; ordering bugs would likely appear only under SMP or high interrupt pressure.

## Test/Build Signals
- Build success depends on the included architecture and kernel headers resolving cleanly: `linux/smp.h`, `linux/cpu.h`, `linux/slab.h`, `linux/cpumask.h`, `linux/percpu.h`, `xen/events.h`.
- The presence of concrete entry points means compile coverage is tied to the surrounding config objects; notable symbols are `xen_reschedule_interrupt`, `xen_smp_intr_free`, `xen_smp_intr_init`, `xen_smp_cpus_done`, `xen_smp_send_reschedule`.
- Configuration gating is visible in this file through `CONFIG_X86_64`.
