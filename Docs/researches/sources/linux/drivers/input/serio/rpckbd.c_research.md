# Research: sources/linux/drivers/input/serio/rpckbd.c

## Purpose
`rpckbd.c` implements the Acorn RiscPC keyboard controller driver and presents the IOMD KART keyboard interface as a serio port.

## Important APIs/data structures
`struct rpckbd_data` stores separate TX and RX IRQ numbers. The driver uses IOMD registers `IOMD_KCTRL`, `IOMD_KARTTX`, and `IOMD_KARTRX`. The platform driver name is `"kart"`.

## Control flow
Probe obtains RX and TX IRQs from the platform device, allocates state and serio, initializes callbacks, registers the port, and stores driver data. Open resets the keyboard state machine, drains one RX read, requests RX and TX IRQs, and returns. RX interrupts drain available bytes while the RX-full bit is set and forward them via `serio_interrupt()`. TX interrupts are acknowledged but otherwise unused. Write waits until TX ready and writes the byte.

## Dependencies
The driver depends on Acorn/RiscPC hardware headers, IOMD accessors, platform devices, IRQ handling, and the serio core.

## Integration points
The serio port is `SERIO_8042`, so upper AT keyboard drivers can bind normally. Platform resources provide the IRQ mapping.

## Risks
`rpckbd_write()` busy-waits without a timeout until TX ready. TX IRQ allocation is required even though the handler only returns handled. Remove frees only `rpckbd_data`; the serio structure is freed by serio unregister.

## Test/build signals
Build with RiscPC platform support. Runtime success includes successful IRQ acquisition on open, bytes drained from `IOMD_KARTRX`, and a registered `rpckbd/serio0` port.
