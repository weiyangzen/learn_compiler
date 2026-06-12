# Research: sources/linux/drivers/media/rc/winbond-cir.c

## Purpose
This PNP driver supports Winbond Super I/O consumer IR hardware, including receive, transmit, wake-on-CIR, carrier detection, and LED feedback. It programs wake, enhanced, and serial-port register banks and exposes an rc-core raw IR device.

## Important APIs/data structures
`struct wbcir_data` stores the spinlock, rc device, LED, wake/enhanced/serial I/O bases, IRQ mask, RX state, carrier report state, pulse accumulation, and TX state/buffer/carrier/mask. Enums define register banks, wake protocols, RX states, and TX states. Important functions include register helpers, LED handlers, `wbcir_irq_handler`, RX/TX IRQ helpers, carrier report control, TX mask/carrier/transmit callbacks, wake shutdown programming, hardware init, probe/remove, and PM callbacks.

## Control flow
Probe validates three PNP I/O resources, allocates state, registers LED feedback, allocates and configures an `RC_DRIVER_IR_RAW` device, registers rc-core, reserves I/O regions, requests IRQ, enables wakeup, and initializes hardware. IRQ handling selects bank 0, masks pending interrupt status, handles RX overflow or TX underrun, drains RX FIFO into raw events, and fills TX FIFO from an encoded transmit buffer.

Transmit converts durations to 10 us units, stores a private buffer, and lets IRQ-driven FIFO filling finish the transfer. Shutdown/suspend programs wake compare/mask bytes for supported protocols or disables wake matching, then disables IRQs.

## Dependencies
The file depends on PNP, port I/O, IRQs, spinlocks, LED class, rc-core raw events, PCI vendor IDs, bit reversal helpers, wait/sched support, and wake-capable device PM.

## Integration points
It integrates with rc-core through raw receive, transmit, carrier reporting, TX mask/carrier callbacks, idle callback, wake filter callback, allowed wake protocols, and default `RC_MAP_RC6_MCE`. It integrates with PNP ID `WEC1022` and system shutdown for wake-on-CIR programming.

## Risks
The visible source contains suspicious syntax/comment artifacts in the shutdown area and a switch branch checking `RC_PROTO_RC6_6A_20` inside a group that does not list that case, both worth compile/review attention in this snapshot. Hardware state is banked and protected by a spinlock; missing bank selection can corrupt unrelated registers. Wake programming is protocol-specific and bit-order-sensitive. TX buffer lifetime depends on IRQ completion cleanup.

## Test/build signals
Build/autoload signals are the PNP ID table, `pnp_register_driver`, and module init/exit. Tests should cover PNP resource validation, register reservation failures, RX FIFO decode, overflow, TX FIFO low/empty interrupts, carrier reports, LED trigger, wake filter programming for NEC/RC5/RC6 variants, suspend/resume, shutdown, and compilation around the noted artifacts.
