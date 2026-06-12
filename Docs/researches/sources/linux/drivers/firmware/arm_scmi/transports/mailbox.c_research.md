# Research: sources/linux/drivers/firmware/arm_scmi/transports/mailbox.c

## Purpose
`mailbox.c` implements the SCMI mailbox transport. It uses Linux mailbox channels for signaling and SCMI shared memory for message payload exchange.

## Important APIs/Data Structures
`struct scmi_mailbox` stores mailbox client/channel handles, optional receiver channels, SCMI channel info, mapped shmem, per-channel mutex, and shmem IO ops.

`mailbox_chan_validate()` validates device-tree `mboxes` and `shmem` combinations and maps logical A2P/P2A channel indexes.

`scmi_mailbox_ops` implements `scmi_transport_ops`: availability, setup/free, send, TX done, response/notification fetch, channel clear, and polling.

`scmi_mailbox_desc` advertises max timeout, max queued messages, and shmem payload size.

## Control Flow
Channel setup validates DT layout, maps shmem, configures a mailbox client, requests the main channel plus optional receiver channels, and stores transport state in `cinfo`.

Sending locks `chan_lock` before `mbox_send_message()` so SCMI timeouts track only one active mailbox transaction. `tx_prepare()` writes the SCMI shmem payload. `rx_callback()` reads the shmem header and enters the SCMI core RX callback, after rejecting spurious A2P IRQs when the channel is not free.

Clearing a P2A channel marks shmem free and optionally sends an interrupt/doorbell back through the platform receiver or main channel.

## Dependencies
The file depends on Linux mailbox framework, OF phandle parsing, platform drivers, SCMI shared-memory core ops, and `common.h` transport macros.

## Integration Points
It binds to `compatible = "arm,scmi"` via `DEFINE_SCMI_TRANSPORT_DRIVER()` and `module_platform_driver()`. The SCMI core provides `core->shmem` and `core->rx_callback`.

## Risks
DT mailbox/shmem combinations are subtle; invalid counts or non-distinct shmem regions abort setup. The explicit mutex serializes the mailbox queue to keep SCMI timeout semantics sane. Spurious late IRQs are detected only when `knows_txdone` and shmem ownership indicate the platform has not released the channel.

## Test/Build Signals
Build with `CONFIG_ARM_SCMI_TRANSPORT_MAILBOX`. Runtime validation includes channel request success, no invalid descriptor warnings, successful shmem mapping, proper send/receive callbacks, no spurious IRQ warnings under normal operation, and poll completion when polling mode is used.
