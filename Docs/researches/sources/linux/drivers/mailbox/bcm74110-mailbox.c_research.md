# Research: sources/linux/drivers/mailbox/bcm74110-mailbox.c

## Purpose
This driver manages the Broadcom BCM74110 mailbox transport, including link training, shared-memory service setup, service message routing, and mailbox channel exposure for PMC, SCMI, and DPFE services.

## Important APIs/Data Structures
- `struct bcm74110_mbox` owns the mapped base, selected TX/RX hardware mailbox indices, RX IRQ, service-init response list, mailbox controller, and per-channel private state.
- `struct bcm74110_mbox_msg` wraps queued service-init responses and defines header bitfields for version, request/reply, service, function, length, and slot.
- `struct bcm74110_mbox_chan` tracks per-service enable state, shared-memory slot, service type, and backpointer to the controller.
- `bcm74110_mbox_chan_ops` provides send, startup, and shutdown.

## Control Flow
Probe maps registers, reads `brcm,tx` and `brcm,rx`, requests the RX IRQ, masks and clears interrupts, allocates one channel per service ID, registers the mailbox controller, then initializes hardware. Initialization enables queues, unmasks not-empty interrupts, performs a three-step link-training handshake through service-init messages, and configures shared-memory TX/RX ranges. The ISR clears all IRQ status and drains RX messages while the RX FIFO is non-empty. Service-init replies are queued on a protected list for synchronous training/setup waits; service messages for PMC, SCMI, and DPFE deliver `mbox_chan_received_data()` when the target channel is enabled. Client send creates a service request header and writes it to the TX data register.

## Dependencies
The driver depends on platform MMIO, one IRQ, OF compatible `brcm,bcm74110-mbox`, `brcm,tx` and `brcm,rx` properties, mailbox controller APIs, linked lists, spinlocks, and bitfield helpers.

## Integration Points
Device tree clients use two mailbox cells: service type and shared-memory slot. The driver maps supported service IDs directly to controller channel indices. Clients are expected to use the shared-memory area implied by the configured slot; the mailbox message itself is a notification header.

## Risks
Link training is synchronous and timeout-based, so boot depends on timely service-init replies. Shared-memory slot validation is narrow and tied to constants in this driver. Service notifications deliver `NULL` data, so clients must coordinate payloads elsewhere. The source should be checked carefully for local syntax integrity; in this repository copy the earlier suspicious duplicate signature was not present at the verified BCM74110 location, but similar generated duplication exists in other listed sources.

## Test/Build Signals
Build should validate bitfield macros, list handling, and shutdown callback wiring. Runtime tests should cover TX/RX property parsing, link-training retry behavior, shared-memory init acknowledgements, unsupported service rejection, per-channel startup enable/disable, RX FIFO draining, and shutdown link-stop handling.
