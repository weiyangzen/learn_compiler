# Research: sources/linux/arch/sparc/kernel/irq_64.c

## Purpose
Provides the SPARC64 IRQ subsystem glue for both sun4u and sun4v systems. It allocates IRQ descriptors, bridges hardware interrupt sources into Linux IRQ chips, configures hypervisor or UPA interrupt delivery, maintains pending interrupt-vector queues, and initializes mondo queues and PROM timer shutdown at boot.

## Important APIs/Data Structures
- `ivector_table` and `struct ino_bucket` are the core interrupt-vector storage for sysino delivery.
- `struct irq_handler_data` stores either `(dev_handle, dev_ino)` or `sysino`, plus the embedded bucket and register addresses.
- IRQ chip implementations: `sun4u_irq`, `sun4v_irq`, and `sun4v_virq`.
- Public/visible functions include `irq_alloc()`, `irq_free()`, `build_irq()`, `sun4v_build_irq()`, `sun4v_build_virq()`, `handler_irq()`, `fixup_irqs()`, `init_irqwork_curcpu()`, `sun4v_register_mondo_queues()`, and `init_IRQ()`.

## Control Flow
- `irq_init_hv()` negotiates the hypervisor interrupt API version and decides whether all sun4v interrupts must use cookie-based VIRQs.
- Build paths either allocate IRQs for sun4u IMAP/ICLR-backed INOs or for sun4v cookie/sysino sources, then install the proper `irq_chip` and handler data.
- `handler_irq()` clears the softint, atomically grabs the pending bucket chain from the per-CPU irq-work slot, switches to the hardirq stack, and dispatches each queued IRQ via `generic_handle_irq()`.
- Hypervisor-backed chip methods program target CPU, enable/disable state, and EOI state with `sun4v_intr_*` or `sun4v_vintr_*`.
- Boot init sets up the ivector table, disables PROM timers, allocates and registers mondo/error queues, clears pending softints, and enables interrupt reception.

## Dependencies
- Depends on hypervisor APIs (`hvapi.c` + `hvcalls.S` wrappers), per-CPU trap block state, stack helpers from `entry.h`, and platform I/O access helpers.
- Uses generic Linux IRQ core, hotplug, and softirq infrastructure.

## Integration Points
- Central SPARC64 bridge between raw interrupt delivery (UPA/sysino/cookie/mondo) and generic Linux IRQ handling.
- Ties directly into SMP bootstrap via mondo queue setup and into CPU hotplug via `fixup_irqs()`.

## Risks
- Multiple delivery models coexist: sun4u IMAP/ICLR, sun4v sysino, and sun4v cookie VIRQs. Mixing them incorrectly would strand interrupts or misroute EOIs.
- The handler depends on the exact `ino_bucket` layout and per-CPU queue semantics shared with assembly vector code.
- Early boot queue registration cannot rely on normal PROM/debug services and has strict ordering requirements.

## Test/Build Signals
- Build signals include successful compilation of all IRQ chip variants and init routines.
- Runtime signals are successful IRQ affinity changes, boot-time `SUN4V: Using IRQ API major ...` logs, correct timer interrupt presence, and absence of hypervisor error printk messages during enable/EOI paths.
