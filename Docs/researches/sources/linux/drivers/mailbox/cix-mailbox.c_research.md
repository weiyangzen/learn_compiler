# Research: sources/linux/drivers/mailbox/cix-mailbox.c

## Purpose
This driver exposes the CIX Sky1 mailbox controller. It supports four transfer types: doorbell, register window, FIFO, and fast channels, with separate device instances configured as TX or RX.

## Important APIs/Data Structures
- `struct cix_mbox_priv` stores the device, IRQ, direction, MMIO base, channel private records, mailbox channels, controller, and shared-memory offset mode.
- `struct cix_mbox_con_priv` records the channel type, index, and channel pointer.
- `union cix_mbox_msg_reg_fifo` documents register/FIFO payload layout, where the first word carries byte length.
- `cix_mbox_chan_ops` implements send, startup, and shutdown.
- Register macros define 32 message words, doorbell/ack registers, fast-channel interrupt registers, FIFO registers, and interrupt enable/status/clear registers.

## Control Flow
Probe maps the resource, detects whether the first 0x80 bytes are used as shared memory, reads the IRQ, parses `cix,mbox-dir` as `tx` or `rx`, initializes 11 channels, and registers the controller. Send rejects non-TX instances, then dispatches by channel type. Doorbell writes the doorbell bit; register mode writes message words then rings doorbell; FIFO mode writes the watermark and FIFO words then enables FIFO-empty interrupt; fast mode writes one fast interrupt register. Startup requests the shared IRQ and enables the interrupt sources appropriate for the channel type and direction. The ISR dispatches to type-specific handlers that clear status, read register/FIFO/fast data, deliver received data, or mark TX done on ACK/empty events. Shutdown disables the corresponding interrupt sources and frees the IRQ.

## Dependencies
The driver depends on platform MMIO, one IRQ, mailbox controller APIs, device property parsing, OF compatible `cix,sky1-mbox`, and the board-supplied direction property.

## Integration Points
The controller exposes fixed channel indices: 0-7 fast channels, 8 doorbell, 9 FIFO, and 10 register. `of_xlate` is left NULL, so integration relies on direct channel indexing as understood by the mailbox framework and device tree binding. RX and TX are separate roles, selected per device instance.

## Risks
Every channel startup requests the same IRQ with the channel as `dev_id`; multiple active channels require the interrupt sharing model to match platform behavior. Register/FIFO payload length comes from the first word and must not exceed 128 bytes. Doorbell TX startup changes `txdone_method` to ACK. Shared-memory offset mode subtracts 0x80 from register offsets, so resource alignment is significant.

## Test/Build Signals
Build should verify fixed channel initialization and all transfer-type dispatch paths. Runtime tests should cover both TX and RX instances, each channel type, invalid direction property handling, FIFO overflow/underflow logging, fast-channel index validation, and IRQ enable/disable symmetry.
