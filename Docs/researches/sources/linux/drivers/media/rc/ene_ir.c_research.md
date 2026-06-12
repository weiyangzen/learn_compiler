# Research: sources/linux/drivers/media/rc/ene_ir.c

## Purpose
This PNP driver supports ENE KB3926-family CIR receivers/transceivers. It registers a raw IR rc-core device, handles receive ring buffers, optional learning/carrier reporting, optional transmit, wake support, and hardware-specific revision handling.

## Important APIs/Data Structures
The implementation operates on `struct ene_device` from `ene_ir.h`. Register helpers read/write indexed I/O registers. Key paths include hardware detection, RX buffer setup/restoration, RX input selection, IRQ status/ISR, TX carrier/transmitter setup, TX sample feeding, rc-core open/close, transmit, learning mode, carrier report, suspend/resume, and shutdown.

## Control Flow
Probe validates PNP I/O and IRQ resources, detects chip revision/features, configures rx sample buffers, initializes rc-core callbacks, registers the rc device, claims I/O ports, and requests a shared IRQ. Opening enables RX hardware; IRQ handling acknowledges hardware flags, feeds TX samples when TX interrupts arrive, reads RX samples from main/extra/fan buffers, converts them to `ir_raw_event`s, and dispatches them. Transmit prepares state, enables TX, queues initial samples, and waits for completion. Remove unregisters rc-core, disables RX, restores buffers, frees IRQ/ports, and releases memory.

## Dependencies
It depends on PNP, I/O port access, IRQs, spinlocks, timers/completions, rc-core raw IR APIs, and ENE register definitions from `ene_ir.h`.

## Integration Points
The driver exposes receive and optional transmit operations through rc-core. Wake support is tied to PNP power management and firmware wake bits. Module parameters tune sample period, learning mode, debug, and TX simulation.

## Risks
Hardware revision quirks, extra-buffer validation, and fan-input timing are delicate. TX simulation is explicitly dangerous. IRQ and register access are spinlock-protected; missed acknowledgments or pointer errors can lose samples or wedge RX/TX.

## Test/Build Signals
Build requires `CONFIG_IR_ENE`. Runtime signals include PNP IDs `ENE0100/0200/0201/0202`, chip/revision logs, rc device registration, valid raw IR decoding, optional TX completion, and suspend wake behavior.
