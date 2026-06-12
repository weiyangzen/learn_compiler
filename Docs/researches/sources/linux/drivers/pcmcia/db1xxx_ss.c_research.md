# Research: sources/linux/drivers/pcmcia/db1xxx_ss.c

## Purpose
This file implements PCMCIA socket services for Alchemy Db/Pb1xxx development boards. It abstracts several board variants with different card-detect, voltage-sense, power-control, and IRQ wiring while registering static-map PCMCIA sockets with the core.

## Important APIs/data structures
- `struct db1x_pcmcia_sock` embeds `struct pcmcia_socket` and stores socket number, virtual/physical I/O and memory bases, previous flags, IRQs/GPIOs, and board type.
- Board-type constants distinguish default Db1xxx, DB1200, PB1100/PB1500, and DB1300 layouts.
- `db1x_pcmcia_operations` provides `pccard_operations` for status, socket configuration, and static I/O/memory mapping.
- `db1x_pcmcia_socket_driver` is the platform driver named `db1xxx_pcmcia`.

## Control flow
Probe identifies the board through BCSR, collects named IRQ and memory resources, converts GPIO card-detect resources where needed, ioremaps the I/O window, fills the socket with `pccard_static_ops`, installs IRQ handlers, disables STSCHG until after reset, and registers the socket. Card-detect IRQ handling differs by board: older boards use both-edge GPIO IRQs; DB/PB1200-style boards use paired insert/eject threaded IRQs and enable only the currently inactive line. `set_socket()` encodes Vcc/Vpp, reset, and buffer enable bits into `BCSR_PCMCIA`; after reset deassertion it waits and reenables STSCHG. Status reads combine board-specific detect logic, voltage-sense bits, power state, and reset state.

## Dependencies
The driver depends on Alchemy board-control/status registers (`bcsr_*`), Au1x00 machine headers, platform resources, GPIO and IRQ APIs, MIPS I/O port base behavior, and PCMCIA socket services.

## Integration points
It integrates with the PCMCIA core through `pcmcia_register_socket()` and `pccard_static_ops`, reporting changes via `pcmcia_parse_events()`. Platform board files must provide named `card`, `insert`, `stschg`, `eject`, `pcmcia-attr`, `pcmcia-mem`, and `pcmcia-io` resources as appropriate.

## Risks
Board-specific signal layout is central: wrong board identification or missing resources prevents probing or yields wrong voltage/detect status. STSCHG bouncing is handled by disabling the IRQ until reset completes; changing that sequence may cause event storms. The MIPS I/O remap subtracts `mips_io_port_base`, which is subtle and easy to break during cleanup or refactoring.

## Test/build signals
Build is controlled by `CONFIG_PCMCIA_ALCHEMY_DEVBOARD`. Runtime signals include probe logging with physical I/O/attribute/memory addresses and IRQs, card insertion/ejection events, correct 3 V/5 V status reporting, and working resource windows on the supported Db/Pb1xxx boards.
