# Research: sources/linux/drivers/input/serio/ioc3kbd.c

## Purpose
`ioc3kbd.c` implements an SGI IOC3 PS/2 serio driver with separate keyboard and auxiliary ports backed by IOC3 serial keyboard/mouse registers.

## Important APIs/data structures
`struct ioc3kbd_data` stores the MMIO register block, keyboard and AUX serio ports, existence flags, and IRQ. The file defines keyboard/AUX write, start, stop, interrupt, probe, and remove paths. The platform ID table matches `"ioc3-kbd"`.

## Control flow
Probe maps IOC3 registers, obtains an IRQ, allocates shared driver state plus two `struct serio` ports, registers both ports, requests the shared IRQ, and enables port clamps in `km_csr`. Start/stop toggle per-port existence flags. The interrupt handler reads keyboard and mouse receive registers and forwards up to three valid bytes from each side through `serio_interrupt()`.

## Dependencies
The driver depends on platform devices, MMIO helpers, the serio core, IRQ handling, and SGI IOC3 register definitions from `<asm/sn/ioc3.h>`.

## Integration points
Upper keyboard and mouse protocol drivers bind to the two `SERIO_8042` ports. The shared IRQ feeds both ports, while start/stop prevents delivery to unregistered or stopped ports.

## Risks
IRQ registration happens after serio port registration, so early open/start behavior depends on no data needing service before the IRQ is active. There is no parity/error flag propagation from IOC3 reads in this file. Write paths busy-wait for pending bits with a fixed timeout.

## Test/build signals
Build with SGI IOC3 platform support. Runtime success shows two IOC3 serio ports, successful IRQ request, and input bytes processed from `k_rd` and `m_rd` without write timeouts.
