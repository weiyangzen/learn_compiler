# Research: sources/linux/drivers/mailbox/mailbox-mpfs.c

## Purpose
This driver implements the Microchip PolarFire SoC system-controller mailbox. It sends MSS service commands through system-controller registers and returns response status/payloads to mailbox clients.

## Important APIs/Data Structures
- `struct mpfs_mbox` owns the mailbox controller, device, IRQ, control/mailbox/interrupt mappings, one channel, current response pointer, syscon regmaps, and response offset.
- Client-facing `struct mpfs_mss_msg` and `struct mpfs_mss_response` come from `soc/microchip/mpfs.h`.
- `mpfs_mbox_ops` implements send, startup, shutdown, and polling last-tx-done.
- The driver supports both modern syscon/regmap access and an older direct-MMIO device tree format.

## Control Flow
Probe allocates state, first tries to locate `microchip,mpfs-control-scb` and `microchip,mpfs-sysreg-scb` syscon regmaps plus the mailbox data resource, then falls back to older direct resources if syscon lookup fails. It reads the IRQ, initializes a one-channel controller with polling txdone, and registers it. Startup requests the IRQ. Send stores the response pointer and response offset, rejects busy controller state, writes optional command data into mailbox memory including trailing partial bytes, constructs the service control request from mailbox offset and opcode, and writes it through regmap or MMIO. Last-tx-done returns false while busy, then captures service status bits into the response. The IRQ clears the message interrupt and reads response payload words into `response->resp_msg`, then calls `mbox_chan_received_data()`.

## Dependencies
The driver depends on platform IRQs, MMIO resources, optional syscon regmaps, mailbox controller APIs, and Microchip MPFS service message definitions.

## Integration Points
There is one mailbox channel. Clients provide command opcode, command data, mailbox offsets, response buffer, response size, and response offset through MPFS-specific message structures. Completion uses a combination of IRQ-delivered response data and polling status extraction in `last_tx_done()`.

## Risks
Only one outstanding response pointer is stored in controller state, so concurrent users must be serialized by the mailbox framework. Response memory must be allocated by the client or IRQ handling logs an error. Failed services may not generate interrupts, so status is checked in `last_tx_done()`. The old-format fallback keeps compatibility but increases resource-layout sensitivity.

## Test/Build Signals
Build should validate syscon/regmap and MPFS SoC header dependencies. Runtime tests should cover syscon and old-DT probe paths, busy rejection, command data with non-word-aligned sizes, interrupt clearing, response payload reads, failed-service status via polling, and IRQ request/free on startup/shutdown.
