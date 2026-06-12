# Research: sources/linux/drivers/input/serio/maceps2.c

## Purpose
`maceps2.c` drives the two PS/2 ports in the SGI O2 MACE controller, exposing keyboard and mouse ports through the serio subsystem.

## Important APIs/data structures
`struct maceps2_data` binds a MACE PS/2 hardware port to an IRQ. Static arrays hold two port data records and two `struct serio` pointers. Register bit definitions describe transmit, receive, reset, clock, and error status/control bits.

## Control flow
Module init registers a platform driver, allocates a synthetic platform device, fills the two hardware port pointers and IRQs, and adds the device. Probe allocates and registers two serio ports. Each serio open requests its IRQ, resets the hardware port, and enables RX/TX. Interrupts read one received byte when RX is full and forward it via `serio_interrupt()`. Close resets the port and frees the IRQ.

## Dependencies
The driver depends on SGI IP32 MACE architecture headers, platform devices, IRQs, delays, and the serio core.

## Integration points
Upper PS/2 keyboard/mouse drivers bind to the two `SERIO_8042` ports. The driver bridges MACE register I/O to the generic serio byte stream.

## Risks
The write path busy-waits for TX empty up to a fixed timeout and returns `-1` rather than a specific errno. Interrupt handling does not propagate parity/framing errors despite status bits being defined. The module creates its own platform device, so architecture setup must ensure MACE pointers are valid.

## Test/build signals
Build with SGI O2/IP32 support. Runtime success is two registered `mace/serio*` ports, successful IRQ allocation on open, and keyboard/mouse bytes delivered from MACE RX registers.
