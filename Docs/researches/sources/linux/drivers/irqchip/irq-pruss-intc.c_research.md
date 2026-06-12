# Research: sources/linux/drivers/irqchip/irq-pruss-intc.c

## Purpose
This platform driver supports the TI PRU-ICSS/ICSSG interrupt controller. It maps PRUSS system events to channels, channels to host interrupts, and host interrupts to Linux chained IRQ handlers.

## Important APIs/data structures
- `struct pruss_intc` stores event-to-channel state, channel-to-host state, parent host IRQs, MMIO base, irq domain, SoC limits, and a mutex.
- `struct pruss_intc_map_record` tracks each mapping value and reference count.
- `pruss_intc_irq_domain_xlate()` validates three-cell specifiers: system event, channel, and host.
- `pruss_intc_map()` and `pruss_intc_unmap()` program CMR/HMR registers and enable/disable events and hosts.

## Control flow
Probe obtains SoC match data, maps registers, reads optional reserved host IRQ bits, resets controller mapping state, creates a linear domain for system events, and installs chained handlers for each non-reserved host interrupt. IRQ translation validates requested mappings and prevents conflicting reuse. Domain map reference-counts and programs the hardware path from system event to host interrupt. The chained handler reads `HIPIR`, dispatches each pending system event, and clears unmapped events to prevent repeated interrupts.

## Dependencies
The driver depends on platform devices, OF match data, chained IRQ helpers, linear IRQ domains, module reference handling, and PRUSS INTC MMIO semantics.

## Integration points
Consumers encode PRUSS interrupts as `<sys_event channel host>`. The driver supports `ti,pruss-intc` with 64 events/10 hosts and `ti,icssg-intc` with 160 events/20 hosts. Parent host interrupts are named `host_intr0` through `host_intr7`.

## Risks
Mapping conflicts return `-EBUSY`, so multiple PRU clients must coordinate channel and host choices. Reserved host bits skip parent IRQ setup; an incorrect `ti,irqs-reserved` mask can make valid events undeliverable. Manual ack of unmapped events hides repeated firmware mistakes after one warning.

## Test/build signals
Build requires `CONFIG_TI_PRUSS_INTC`-style platform support and IRQ domains. Runtime signals include successful chained handler installation for expected host IRQs, correct event/channel/host validation, pending-state get/set behavior, and clean removal that disposes all mappings.
