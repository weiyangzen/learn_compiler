# Research: sources/linux/drivers/pcmcia/sa1111_generic.c

## Purpose
Implements generic SA1111 PCMCIA controller support, handling register-level socket status, reset/bus control, IRQ setup, and dispatch to machine-specific power code.

## Important APIs/data structures
Exports `sa1111_pcmcia_socket_state()`, `sa1111_pcmcia_configure_socket()`, and `sa1111_pcmcia_add()`. Uses `struct sa1111_pcmcia_socket` from `sa1111_generic.h`, SA1111 register offsets `PCCR`, `PCSSR`, `PCSR`, and six SA1111 IRQ indices.

## Control flow
Probe enables the SA1111 device, claims its register region, initializes sleep/float state, then selects Jornada720 or Neponset board initialization by machine type. `sa1111_pcmcia_add()` gets the clock and SA1111 IRQs, assigns socket status/card IRQs per socket, initializes each socket, and invokes the supplied add callback. Status reads `PCSR` bits into `pcmcia_state`; configure updates socket-specific `PCCR` bits under interrupt disable.

## Dependencies
Depends on the SA1111 bus framework, machine-type checks, SoC PCMCIA core, and SA11xx timing/resource helpers.

## Integration points
Board files `sa1111_jornada720.c` and `sa1111_neponset.c` supply power callbacks and call `sa1111_pcmcia_add()` with `sa11xx_drv_pcmcia_add_one()`.

## Risks
The configure function builds set masks using both socket bits then masks by target socket; maintaining that mask discipline is critical. IRQ lookup failures abort setup before any sockets are added. Device removal walks a linked list of allocated sockets.

## Test/build signals
Registered through `sa1111_driver_register()` at `fs_initcall()`. Runtime validation includes SA1111 device enable, memory region claim, board init success, IRQ delivery, and proper socket removal.
