# Research: sources/linux/arch/csky/kernel/smp.c

## Purpose
This implementation file provides the smp.c architecture-specific runtime logic for sources/linux/arch/csky/kernel. The visible entry points center on `DEFINE_PER_CPU`, `handle_ipi`, `void`, `set_send_ipi`, and `send_ipi_message` and the file uses local macros such as architecture encodings to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `DEFINE_PER_CPU`, `handle_ipi`, `void`, `set_send_ipi`, `send_ipi_message`, `arch_show_interrupts`, `arch_send_call_function_ipi_mask`, `arch_send_call_function_single_ipi`, `ipi_stop`, and `smp_send_stop`. Important types or declarations: `enum ipi_message_type`, `struct ipi_data_struct`, `struct cpumask`, `struct seq_file`, `struct device_node`, `struct task_struct`, and `struct mm_struct`. Direct dependencies exposed in the file include `linux/module.h`, `linux/init.h`, `linux/kernel.h`, `linux/mm.h`, `linux/sched.h`, `linux/kernel_stat.h`, `linux/notifier.h`, `linux/cpu.h`, `linux/percpu.h`, and `linux/delay.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `DEFINE_PER_CPU`, `handle_ipi`, `void`, `set_send_ipi`, and `send_ipi_message` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/module.h`, `linux/init.h`, `linux/kernel.h`, `linux/mm.h`, `linux/sched.h`, `linux/kernel_stat.h`, `linux/notifier.h`, `linux/cpu.h`, `linux/percpu.h`, `linux/delay.h`, `linux/err.h`, and `linux/irq.h`. Conditional behavior is gated by `CONFIG_CPU_HAS_FPU`, `CONFIG_HOTPLUG_CPU`, and `CONFIG_IRQ_WORK`.

## Integration Points
`sources/linux/arch/csky/kernel/smp.c` integrates upward with generic kernel subsystems through exported routines such as `DEFINE_PER_CPU`, `handle_ipi`, `void`, `set_send_ipi`, `send_ipi_message`, and `arch_show_interrupts` and downward with architecture support from `linux/module.h`, `linux/init.h`, `linux/kernel.h`, `linux/mm.h`, `linux/sched.h`, and `linux/kernel_stat.h`. It is typically selected when the `sources/linux/arch/csky/kernel` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. Conditional compilation via `CONFIG_CPU_HAS_FPU`, `CONFIG_HOTPLUG_CPU`, and `CONFIG_IRQ_WORK` can hide build or runtime regressions in less common configurations.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area. Important coverage should include configurations gated by `CONFIG_CPU_HAS_FPU`, `CONFIG_HOTPLUG_CPU`, and `CONFIG_IRQ_WORK`.
