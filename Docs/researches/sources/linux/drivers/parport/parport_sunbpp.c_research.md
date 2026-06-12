# Research: sources/linux/drivers/parport/parport_sunbpp.c

## Purpose
`parport_sunbpp.c` implements the low-level parport driver for SPARC/SBus SUNW,bpp bidirectional parallel port hardware. It maps SBus BPP registers to generic parport operations and registers each Open Firmware matched platform device as a parport.

## Important APIs and Data Structures
- `parport_sunbpp_ops` provides the `struct parport_operations` implementation for data, control, status, IRQ, direction, state, and IEEE 1284 helper transfers.
- `struct bpp_regs` register access is performed through SBus read/write helpers against `p->base`.
- `bpp_match[]` matches Open Firmware nodes named `SUNW,bpp`.
- `bpp_sbus_driver` is the platform driver registered by `module_platform_driver()`.

## Control Flow
The platform probe obtains the IRQ from platform arch data, maps the register resource with `of_ioremap()`, duplicates the operation table, registers a parport with `parport_register_port()`, requests the IRQ using `parport_irq_handler()`, enables device interrupts, forces forward data direction, stores the parport in driver data, and announces the port. Remove reverses this sequence: it unannounces the port, disables/free IRQ, unmaps registers, drops the parport reference, frees the duplicated operation table, and clears driver data.

## Dependencies
The file depends on SPARC/SBus-specific headers and helpers (`asm/sunbpp.h`, `sbus_read*`, `sbus_write*`, OpenPROM-related resource mapping), platform device and OF matching APIs, and the parport core plus IEEE 1284 helper functions.

## Integration Points
Generic parport clients interact through the operation table after `parport_announce_port()`. Interrupts are routed through the shared parport IRQ handler. Sysctl/proc and parport bus-device exposure are handled by core parport registration in `share.c` and `procfs.c`.

## Risks
The hardware uses inverted or translated control/status bits, so mapping mistakes can invert printer handshakes. Probe relies on `op->archdata.irqs[0]` and a valid OF resource. The operation table is duplicated per device and must be freed after unregistering the parport. There is a duplicated `.ecp_write_addr` initializer, which is harmless in C initialization semantics only if accepted by the compiler but is a maintenance warning signal.

## Test and Build Signals
Build signals require SPARC/SBus-capable configuration and parport support. Runtime validation includes OF matching for `SUNW,bpp`, successful `sunbpp at` log output, IRQ registration, visible `parportN`, and correct control/status behavior with a parallel peripheral. Remove/unload should leave no mapped resource or IRQ.
