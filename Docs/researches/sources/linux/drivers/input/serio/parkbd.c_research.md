# Research: sources/linux/drivers/input/serio/parkbd.c

## Purpose
`parkbd.c` drives a simple parallel-port adapter that connects an AT or XT keyboard to a PC parallel port and presents it as a serio keyboard port.

## Important APIs/data structures
Module parameters select the parallel port number and keyboard mode (`SERIO_8042` AT by default, XT as mode 0). Global state tracks bit buffer, bit counter, last transition time, write state, and the single parport/serio device. `PARKBD_CLOCK` and `PARKBD_DATA` map adapter lines.

## Control flow
The parport driver attaches only to the selected port, registers and claims an exclusive parport device with `parkbd_interrupt()` as callback, allocates a serio port, initializes adapter lines, and registers the port. Interrupt callbacks either clock out host-to-keyboard bits for AT mode writes or sample incoming keyboard bits and assemble bytes. Completed receive frames are sent via `serio_interrupt()`. Detach releases and unregisters resources.

## Dependencies
The driver depends on the parallel port subsystem, serio core, module parameters, and jiffies timing.

## Integration points
Upper keyboard drivers bind to the created serio port. The parallel port subsystem supplies interrupt callbacks and port claim/release lifecycle.

## Risks
The driver is global/single-instance and uses timing based on `HZ/100`, so it is sensitive to missed callbacks and adapter electrical behavior. AT writes are unsupported in XT mode. There is little validation of frame parity/stop bits beyond fixed bit counts.

## Test/build signals
Build with parport and serio support. Runtime success includes `serio: PARKBD AT/XT adapter on ...`, claimed selected parport, and keyboard bytes reaching the serio stack.
