# Research: sources/linux/drivers/mailbox/pcc.c

## Purpose
`pcc.c` implements ACPI Platform Communication Channel support as a Linux mailbox controller. It parses PCCT subspaces, exposes each subspace as a mailbox channel, maps client shared memory, rings platform doorbells, and handles command completion through interrupts or polling.

## Important APIs/data structures
`struct pcc_chan_info` wraps exported `struct pcc_mbox_chan` plus doorbell, platform IRQ ack, command complete/update, and error registers, platform IRQ data, subspace type, and in-use flag. `struct pcc_chan_reg` caches a GAS pointer, optional MMIO virtual address, and masks. Exported client helpers are `pcc_mbox_request_channel()` and `pcc_mbox_free_channel()`. Mailbox ops are `pcc_send_data`, `pcc_startup`, `pcc_shutdown`, and `pcc_last_tx_done`.

## Control flow
`pcc_init()` runs at postcore init, checks ACPI availability, counts valid PCCT subspaces, and creates a platform bundle named `PCCT`. Probe obtains the PCCT table, allocates channels and per-channel info, decides IRQ versus poll txdone from PCCT flags, parses each subspace's IRQ, doorbell, completion/update/error registers, and shared memory metadata, then registers the controller. Clients request a subspace by index through `pcc_mbox_request_channel()`, which maps shared memory and binds the mailbox client. Sending updates the command register, rings the doorbell, and marks the channel in use for IRQ-backed master channels. IRQ handling acknowledges the platform IRQ, filters shared IRQs, checks command complete and error status, calls RX and txdone callbacks, and acknowledges slave commands when needed.

## Dependencies
This file depends on ACPI PCCT structures, GAS read/write helpers, ACPI GSI mapping, platform devices, mailbox client/controller APIs, and early init ordering.

## Integration points
PCC clients such as CPPC request subspace IDs and access the mapped shared memory returned in `struct pcc_mbox_chan`. The mailbox framework provides locking, txdone, and client callbacks; PCC-specific helper APIs expose PCCT metadata.

## Risks
Register masks and subspace type handling must exactly match ACPI PCCT semantics. Shared level interrupts require an ACK register and `chan_in_use` filtering. Probe only calls `acpi_put_table()` on error in the shown path, so lifetime assumptions follow ACPI table handling. Polling completion depends on firmware updating command-complete bits.

## Test/build signals
Signals include PCCT detection count, successful GAS mapping with valid bit widths, correct handling of IRQ and non-IRQ PCCT modes, client subspace request/free mapping lifecycle, command complete/error behavior, and early availability for ACPI processor users.
