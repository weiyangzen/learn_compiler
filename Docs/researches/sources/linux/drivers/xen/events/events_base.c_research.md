# Research: sources/linux/drivers/xen/events/events_base.c

## Purpose
This file is the common Xen event-channel to Linux IRQ bridge. It allocates IRQ descriptors for Xen event channels, VIRQs, IPIs, and PIRQs; dispatches upcalls into `generic_handle_irq()`; manages masking, late EOI, CPU affinity, suspend/resume rebinding, and the choice between FIFO and 2-level event-channel ABIs.

## Important APIs and Data Structures
The central state object is `struct irq_info`, which records IRQ type, event-channel port, CPU binding, mask reasons, EOI state, reference count, and type-specific metadata for PIRQ/VIRQ/IPI/interdomain channels. Important exported APIs include `bind_evtchn_to_irq*()`, `bind_virq_to_irqhandler()`, `bind_interdomain_evtchn_to_irqhandler_lateeoi()`, `unbind_from_irqhandler()`, `irq_from_evtchn()`, `xen_irq_lateeoi()`, `evtchn_get()`, `evtchn_put()`, `notify_remote_via_irq()`, `xen_evtchn_do_upcall()`, `xen_poll_irq*()`, and PIRQ helpers such as `xen_bind_pirq_gsi_to_irq()` and `xen_destroy_irq()`. It defines `xen_dynamic_chip`, `xen_lateeoi_chip`, `xen_pirq_chip`, and `xen_percpu_chip` IRQ chip implementations.

## Control Flow
`xen_init_IRQ()` selects FIFO events when possible and falls back to the 2-level ABI, initializes per-CPU EOI state, registers CPU hotplug callbacks, allocates the event-channel-to-IRQ table, masks live channels, and performs architecture-specific callback setup. Binding flows allocate or locate an `irq_info`, bind a Xen port through event-channel or physdev hypercalls, install an IRQ chip/handler, update lookup tables, and bind the port to a CPU. Upcalls enter `xen_evtchn_do_upcall()`, loop while the vCPU pending bit is set, call ABI-specific `xen_evtchn_handle_events()`, and dispatch each port through `handle_irq_for_port()`.

## Dependencies
The file depends on Xen event-channel, physdev, sched, HVM, vCPU, and xenbus interfaces; Linux IRQ descriptors and IRQ chips; RCU work for delayed IRQ freeing; CPU hotplug; architecture callback/vector support on x86; and `events_internal.h` for ABI-specific operations.

## Integration Points
Xen frontend/backend drivers use this file to bind event channels to Linux IRQ handlers. `evtchn.c` uses refcounted event channels and late EOI. `manage.c` calls `xen_irq_resume()` after suspend. `platform-pci.c` uses `xen_evtchn_do_upcall()` for PCI interrupt based HVM callbacks. PIRQ paths integrate with PCI/MSI setup and Xen physdev ownership.

## Risks
Correctness relies on lock ordering between `irq_mapping_update_lock`, IRQ descriptor locks, per-CPU EOI locks, and `irq_info->lock`. Late EOI handling must avoid re-raising storms while still unmasking channels. Suspend/resume must rebuild all VIRQ, IPI, and PIRQ mappings without stale ports. The source has many configuration-specific branches, so build coverage can miss x86/PVHVM, MSI, and FIFO fallback paths.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_XEN`, `CONFIG_X86`, `CONFIG_XEN_PVHVM`, and `CONFIG_PCI_MSI` combinations. Runtime signals include `/proc/interrupts` showing `xen-dyn`, `xen-dyn-lateeoi`, `xen-pirq`, and `xen-percpu` lines; event-channel delivery through bound handlers; successful CPU hotplug prepare/dead callbacks; suspend/resume restoring event delivery; and no leaked or negative channel accounting.
