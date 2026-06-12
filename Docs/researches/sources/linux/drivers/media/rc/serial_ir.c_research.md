# Research: sources/linux/drivers/media/rc/serial_ir.c

## Purpose
This driver turns legacy serial-port IR receiver/transmitter circuits into an rc-core raw IR device. It measures modem status pin transitions for receive and can drive serial control/TX pins for transmit on supported hardware types.

## Important APIs/data structures
`struct serial_ir_hw` describes each hardware variant: input signal pin, change bit, on/off modem-control values, optional TX callbacks, carrier/duty support, and a spinlock. `struct serial_ir` stores the last timestamp, rc device, synthetic platform device, timeout timer, carrier, and duty cycle. Module parameters select type, I/O port or memory-mapped base, IRQ, sharing, signal sense, TX sense, and softcarrier.

Key functions include `sinp`, `soutp`, `on`, `off`, hardware-specific pulse senders, `frbwrite`, `serial_ir_irq_handler`, `hardware_init_port`, `serial_ir_timeout`, probe/open/close, transmit callbacks, suspend/resume, and module init/exit.

## Control flow
Module init validates the hardware type, sets default COM1-style I/O and IRQ if unspecified, adjusts TX capabilities for hardcarrier mode, registers a platform driver, and creates a platform device. Probe allocates an `RC_DRIVER_IR_RAW` device, attaches TX callbacks according to the selected hardware, requests IRQ and I/O resources, initializes the UART registers, auto-detects active-high/low receiver sense if needed, and registers rc-core.

The IRQ handler filters non-owned interrupts, reads modem status changes, timestamps edges, converts them to pulse/space durations based on sense, applies `frbwrite` noise filtering, rearms a timeout timer, and wakes raw decoding. TX alternates pulse and space callbacks while tracking target edge time.

## Dependencies
The driver depends on low-level UART register definitions, inb/outb I/O, interrupts, platform devices, timers, spinlocks, rc-core raw events, and optional `CONFIG_IR_SERIAL_TRANSMITTER`.

## Integration points
It integrates with rc-core through raw receive callbacks, optional raw transmit callbacks, carrier/duty setters, open/close hooks, and a default `RC_MAP_RC6_MCE` keymap. It also integrates with system resource ownership by reserving serial I/O regions and warning users to disable the normal serial driver.

## Risks
Timing depends on interrupt latency and busy-wait loops, especially for software carrier transmission. Static global state means one device instance. The driver directly manipulates serial hardware and can conflict with 8250/tty drivers if resources are not reserved first. Auto sense detection can be wrong on noisy or active receivers, inverting pulse/space interpretation.

## Test/build signals
Build varies with `CONFIG_IR_SERIAL_TRANSMITTER`. Runtime signals include module parameter validation, successful I/O/IRQ reservation, port existence test, rc device registration, edge receive decoding, timeout event generation, transmit on supported types, suspend/resume register reinitialization, and cleanup of the timeout timer on module exit.
