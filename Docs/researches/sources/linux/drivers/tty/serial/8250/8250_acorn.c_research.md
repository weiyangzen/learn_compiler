# Research: sources/linux/drivers/tty/serial/8250/8250_acorn.c

## Purpose
Supports Acorn expansion-card serial adapters by mapping card resources and registering their 8250-compatible UARTs with the generic 8250 core.

## Important APIs/Data Structures
`struct serial_card_type` describes per-card port count, UART clock, resource type, and offsets. `struct serial_card_info` stores registered line numbers and mapped base. The ecard ID table covers Atomwide 3-port and Serial Port dual-port cards.

## Control Flow
Probe allocates card info, maps the expansion-card resource with `ecardm_iomap()`, initializes a `struct uart_8250_port` template, and loops over offsets calling `serial8250_register_8250_port()`. Remove unregisters each recorded line and frees info.

## Dependencies
Depends on Acorn expansion-card APIs, serial 8250 core, MMIO access, and shared IRQ support.

## Integration Points
Registers as an `ecard_driver` named `8250_acorn`. Port registration enters the generic 8250 ttyS infrastructure and returns line numbers retained for remove.

## Risks
Probe does not unwind already registered ports if a later port registration fails. Remove only unregisters entries greater than zero, so line 0 would not be removed if ever returned. Resource mapping and offsets are card-specific.

## Test/Build Signals
Build is architecture/platform dependent. Runtime checks include ecard match/probe, correct ttyS creation for each card port, shared IRQ operation, and remove-time unregister.
