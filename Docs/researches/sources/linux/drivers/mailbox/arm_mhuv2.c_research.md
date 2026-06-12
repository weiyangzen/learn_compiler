# Research: sources/linux/drivers/mailbox/arm_mhuv2.c

## Purpose
`arm_mhuv2.c` is the ARM MHUv2 mailbox controller driver. It supports unidirectional sender and receiver frames and two transport protocols over channel windows: doorbell and data-transfer.

## Important APIs/Data Structures
Register layout structs model sender/receiver frames and channel windows. `struct mhuv2` stores the mailbox controller, mapped frame, frame type, IRQ, implemented window count, minor revision, parsed protocol array, and doorbell pending lock. `struct mhuv2_mbox_chan_priv` stores per-channel protocol ops, channel-window index, data-transfer window count, or doorbell bit/pending state. Protocol operations are split between `mhuv2_doorbell_ops` and `mhuv2_data_transfer_ops`.

## Control Flow
Probe maps the first OF resource, allocates `struct mhuv2`, chooses TX or RX initialization from compatible `arm,mhuv2-tx` or `arm,mhuv2-rx`, parses `arm,mhuv2-protocols`, verifies total windows/protocol ids, allocates logical mailbox channels, and registers the controller. Sender frames request access-ready, optionally use TX-done IRQs for minor revisions, and otherwise poll. Receiver frames require an IRQ, mask all windows initially, and enable combined interrupts when supported.

## Dependencies
The driver depends on AMBA probing, OF address mapping/properties, mailbox framework, IRQ threading, MMIO accessors, spinlocks, and the public `linux/mailbox/arm_mhuv2_message.h` message format for data-transfer clients.

## Integration Points
Device tree selects logical channels with two cells interpreted by `mhuv2_mbox_of_xlate()`. Doorbell channels map each bit as a mailbox channel; data-transfer windows map a group of windows to one channel. Mailbox callbacks deliver either `NULL` for doorbells or an allocated `arm_mhuv2_mbox_msg` for data-transfer receives.

## Risks
The source subset shows duplicated `mbox_chan_txdone()` and an extra brace in `mhuv2_verify_protocol()`, which are critical build/static-review signals. Busy-wait loops wait for TX completion and access-ready without timeout. Data-transfer send rejects messages whose first word for a round is zero because it must guarantee interrupt generation. Doorbell TX interrupt handling depends on the pending flag and spinlock ordering.

## Test/Build Signals
Build requires `CONFIG_ARM_MHU_V2`, AMBA, mailbox core, and the MHUv2 message header. Runtime validation should cover TX and RX compatibles, protocol parsing failures, doorbell send/receive, data-transfer multi-window ordering, TX-done IRQ and poll fallback, and receiver masking/unmasking on channel startup/shutdown.
