# Research: sources/linux/drivers/hv/mshv_synic.c

## Purpose
This file implements the MSHV SynIC interrupt path and doorbell-port integration. It maps per-CPU SynIC pages, configures SINTs, demultiplexes Hyper-V messages, wakes VPs, completes async hypercalls, drives irqfd resampling, and registers/unregisters doorbell ports for ioeventfd.

## Important APIs/Data Structures
- Per-CPU `synic_pages` stores mapped message, event flags, and event ring pages.
- `mshv_sint_vector` and `mshv_sint_irq` track interrupt delivery.
- `mshv_isr()` is the installed MSHV interrupt handler.
- Message handlers cover doorbells, scheduler VP signal bitsets/pairs, async call completions, APIC EOI, and opaque intercepts.
- Doorbell APIs `mshv_register_doorbell()` and `mshv_unregister_doorbell()` allocate port IDs and issue create/connect/disconnect/delete port hypercalls.
- `mshv_synic_init()` and `mshv_synic_exit()` manage vector setup, per-CPU pages, CPU hotplug state, and reboot notifier.

## Control Flow
Per-CPU init reads SynIC MSRs, memremaps message/event/event-ring pages, enables them, enables the IRQ when needed, configures interception and doorbell SINTs, and sets global SynIC enable. The ISR reads the interception SINT message slot, ignores `HVMSG_NONE`, then tries handlers in order: doorbell, scheduler, async completion, intercept. Handled messages are cleared and EOM is signaled when pending.

Doorbell handling drains queued port IDs from the SynIC event ring, looks up each port in the IDR table, verifies doorbell type, and calls the registered callback in interrupt context. Scheduler messages wake one or more VPs through `kick_vp()`. Async completion locates the partition and completes its wait object. Opaque intercept messages wake the target VP, while APIC EOI messages can be consumed by irqfd ack notifiers.

## Dependencies
The file depends on Linux interrupt, CPU hotplug, reboot notifier, ACPI on non-fixed-vector platforms, `asm/mshyperv.h`, common register helpers, eventfd ack APIs, root partition structures, port table APIs, and Hyper-V SynIC MSR/page ABI types.

## Integration Points
`mshv_root_main.c` initializes/exits SynIC and installs `mshv_isr()` as the MSHV handler. `mshv_eventfd.c` registers irq ack notifiers and doorbell callbacks. `mshv_portid_table.c` backs doorbell ID lookup. VP run loops wait on the queues kicked here.

## Risks
Interrupt context constraints are strict: callbacks cannot sleep, partition lookup depends on RCU, and VP pointers are assumed stable while partitions remain in the hash. Event-ring masking and ring-full handling must not drop doorbells. CPU hotplug setup/teardown must restore SynIC MSRs and unmap pages correctly. Non-x86 vector setup depends on ACPI and a Hyper-V register read.

## Test/Build Signals
Build differs with `HYPERVISOR_CALLBACK_VECTOR`, `CONFIG_ACPI`, and architecture support. Runtime signals include successful CPUHP online setup, working VP kicks from scheduler/intercept messages, async passthrough hypercalls completing, ioeventfd doorbells signaling eventfds, and no unknown-message warnings from `mshv_isr()`.
