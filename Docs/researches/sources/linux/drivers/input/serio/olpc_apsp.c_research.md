# Research: sources/linux/drivers/input/serio/olpc_apsp.c

## Purpose
`olpc_apsp.c` implements the OLPC AP-SP serio driver for XO-1.75/XO-4 systems. It exposes a firmware-implemented keyboard/touchpad PS/2 multiplexer in the Marvell security processor as two serio ports.

## Important APIs/data structures
`struct olpc_apsp` stores the device, keyboard serio, touchpad serio, MMIO base, open count, and IRQ. Register constants cover command, return status, FIFO status, interrupt reset, and interrupt mask registers. Port tags identify keyboard versus touchpad bytes in the upper byte of SP command/status words.

## Control flow
Probe maps WTM registers, obtains IRQ, allocates/registers keyboard and touchpad serio ports, requests the IRQ, enables wakeup, and stores driver data. Open increments a shared open count and enables interrupt 0 on the first open after verifying the SP can accept commands. Writes wait for FIFO space and write a tagged byte to the command register. Interrupts validate completion, read tagged return data, demultiplex to the right serio port, acknowledge/clear the interrupt, reset command selection, and report a wakeup event.

## Dependencies
The driver depends on platform/OF device matching (`"olpc,ap-sp"`), MMIO, IRQs, wakeup helpers, and the serio core.

## Integration points
The keyboard port is `SERIO_8042_XL`; the touchpad port is `SERIO_8042`. Upper input protocol drivers treat them as normal serio devices while this driver hides the AP-SP register protocol.

## Risks
Open-count updates are not locked, so assumptions depend on serio core serialization. The interrupt path treats any non-keyboard tag as touchpad. FIFO-full writes wait only a bounded 50 ms and return timeout if the SP stalls.

## Test/build signals
Build with OF/platform support for OLPC AP-SP. Runtime success shows two `sp/serio*` ports, successful IRQ request, command FIFO readiness on open, and wake-capable input events.
