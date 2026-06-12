# Research: sources/linux/drivers/mailbox/mailbox-altera.c

## Purpose
This driver supports the Altera mailbox IP as a single-channel mailbox controller. It detects whether the instance is a sender or receiver and supports interrupt or polling based operation.

## Important APIs/Data Structures
- `struct altera_mbox` stores sender/receiver role, interrupt mode, IRQ, MMIO base, device, controller, optional RX polling timer, and active channel pointer.
- `enum altera_mbox_msg` defines the two-word client message layout: command and pointer.
- `altera_mbox_ops` implements send, startup, shutdown, last-tx-done, and peek-data.
- Status and interrupt mask helpers wrap pending/full checks and TX/RX interrupt enable bits.

## Control Flow
Probe allocates state and one channel, maps registers, determines sender role by writing and reading the pointer register, optionally records an IRQ, configures controller txdone behavior for sender instances, and registers the controller. Sender startup requests a TX-space interrupt when available. Receiver startup requests an RX-pending interrupt when available, or falls back to a timer that polls every 5 ms. Send rejects receiver instances, checks the full bit, optionally enables TX interrupt, writes pointer first, and then writes command. RX interrupt or timer polling reads pointer and command when pending and delivers the two-word array. TX interrupt disables TX interrupt masking and reports txdone. Shutdown masks interrupts and frees IRQs or deletes the polling timer.

## Dependencies
The driver depends on OF compatible `altr,mailbox-1.0`, platform MMIO, optional IRQ, mailbox controller APIs, Linux timers, and relaxed MMIO accessors.

## Integration Points
The hardware exposes one channel. Clients send a two-word array where word 0 is command and word 1 is pointer, matching the driver's register write ordering. Receiver clients can use mailbox `peek_data()` through the pending status bit.

## Risks
Role detection writes a magic value to the pointer register, so it assumes probing is safe before normal clients run. If RX IRQ request fails, the driver silently falls back to polling. Shutdown writes `~0` to the interrupt mask register, relying on hardware semantics. Payload format is only conventionally enforced by the enum indices.

## Test/Build Signals
Build should validate timer APIs and mailbox callbacks. Runtime tests should cover sender and receiver instances, interrupt and polling receive modes, full FIFO rejection, TX interrupt completion, pending-data peek, and correct pointer-before-command ordering.
