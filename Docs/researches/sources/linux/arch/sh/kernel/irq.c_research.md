# Research: sources/linux/arch/sh/kernel/irq.c

## Purpose
Core SH IRQ dispatch and per-CPU IRQ/softirq stack management.

## Important APIs/Data Structures
- Key functions: `ack_bad_irq()`, `arch_show_interrupts()`, `handle_one_irq()`, `irq_ctx_init()`, `irq_ctx_exit()`, `do_softirq_own_stack()`, `do_IRQ()`, `init_IRQ()`

## Control Flow
ack_bad_irq() counts and reports unexpected vectors. handle_one_irq() decides whether to switch onto the per-CPU hardirq stack before calling generic_handle_irq(). do_IRQ() is the architecture interrupt entry point, and irq_ctx_init()/irq_ctx_exit()/do_softirq_own_stack() manage alternate stacks for hardirq and softirq execution. init_IRQ() initializes the arch IRQ state, and migrate_irqs() supports CPU hotplug.

## Dependencies
- Included headers indicate dependencies on `linux/irq.h`, `linux/interrupt.h`, `linux/module.h`, `linux/kernel_stat.h`, `linux/seq_file.h`, `linux/ftrace.h`, `linux/delay.h`, `linux/ratelimit.h`, `asm/processor.h`, `asm/machvec.h`.

## Integration Points
Connects low-level trap entry to the generic IRQ core, per-CPU statistics, alternate softirq stack support, and the SMP hotplug path. It also provides arch_show_interrupts() for procfs-style interrupt reporting.

## Risks
Interrupt stack switching and nested hardirq/softirq accounting are fragile. Bugs here can corrupt task stacks or preempt_count state and then manifest far away from the actual interrupt source.

## Test/Build Signals
- Build signals are successful linkage against generic IRQ and softirq helpers. Runtime signals are stable interrupt delivery, sensible /proc-style interrupt statistics, and successful IRQ migration during CPU hotplug.
