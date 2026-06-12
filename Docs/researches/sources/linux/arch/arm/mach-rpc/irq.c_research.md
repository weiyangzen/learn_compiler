# Research: sources/linux/arch/arm/mach-rpc/irq.c

## Purpose
Implements interrupt-controller support for the RPC IOMD/IOC hardware, including top-level IRQ dispatch and per-line mask/unmask operations.

## Important APIs/Data Structures
- `iomd_get_irq_nr()` decodes the highest-priority pending IRQ.
- `iomd_handle_irq()` loops over pending sources and forwards them with `generic_handle_irq()`.
- `iomd_irq_mask_ack()`, `iomd_irq_mask()`, and `iomd_irq_unmask()` implement the local `irq_chip`.
- `rpc_init_irq()` initializes the hardware masks, installs the default FIQ handler, sets the global ARM IRQ handler, and configures per-line chip state.

## Control Flow
At boot `rpc_init_irq()` clears/sets the interrupt controller state, points FIQ at the default handler, and registers `iomd_handle_irq()` as the machine IRQ entry. At runtime the handler repeatedly asks `iomd_get_irq_nr()` for the next active source and dispatches it until no sources remain. Individual Linux IRQ enable/disable requests update the right IOMD mask register through the chip callbacks.

## Dependencies
Depends on Acorn IOC/IOMD register accessors, the ARM IRQ core, and FIQ initialization helpers.

## Integration Points
Feeds every RPC peripheral IRQ, including DMA and timer sources. It also pairs with `fiq.S` for default FIQ behavior.

## Risks
Priority decoding and base/mask bookkeeping are platform-specific. Bugs here manifest as lost, stuck, or misrouted interrupts across the whole machine.

## Test/Build Signals
Validation is successful system interrupt delivery, especially timer interrupts, and absence of spurious or unhandled IRQ storms.
