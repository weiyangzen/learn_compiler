# Research: sources/linux/drivers/mailbox/ast2700-mailbox.c

## Purpose
This driver implements the ASPEED AST2700 IPC mailbox controller. It exposes four fixed-size channels, each transferring a 0x20-byte message through per-channel data windows and bit-based trigger/status registers.

## Important APIs/Data Structures
- `struct ast2700_mbox_data` describes the number of channels and bytes per message for matched hardware.
- `struct ast2700_mbox` stores the mailbox controller, message size, TX/RX register windows, and a lock protecting RX enable updates.
- `ast2700_mbox_chan_ops` implements send, startup, shutdown, and polling-based last-tx-done.
- `IPCR_TX_TRIG`, `IPCR_ENABLE`, `IPCR_STATUS`, and `IPCR_DATA` define the hardware programming model.

## Control Flow
Probe verifies an OF node, reads match data, allocates channels and per-channel receive buffers, maps named `tx` and `rx` resources, requests the IRQ, and registers a polling txdone mailbox controller. Startup sets the channel bit in the RX enable register under a spinlock; shutdown clears it. Send checks that the channel is enabled, checks that the previous transmit has completed by reading TX status, writes the message words, and sets the TX trigger bit. The IRQ handler intersects RX enable and RX status, copies each pending channel's data into its per-channel buffer, delivers it to the client, and clears the RX status bit once the FIFO is empty.

## Dependencies
The driver depends on named MMIO resources `tx` and `rx`, a single platform IRQ, OF compatible `aspeed,ast2700-mailbox`, mailbox controller helpers, spinlocks, and `readl`/`writel` MMIO accessors.

## Integration Points
Mailbox clients receive a pointer to the per-channel buffer stored in `chan->con_priv`. TX completion is reported through mailbox polling, with a 5 ms poll period. There is no custom OF translator, so channels are selected through the framework's default indexing semantics.

## Risks
Message buffers are fixed at match-data size and the send path assumes the caller supplies enough words. A channel must be started before send or `-ENODEV` is returned. Concurrent enable/disable is locked, but message data registers are not otherwise serialized outside mailbox framework channel locking.

## Test/Build Signals
Build checks should cover named resource lookup and channel allocation. Runtime validation should test all four channels, startup/shutdown enable bit transitions, busy rejection when TX status remains set, IRQ delivery for enabled channels only, and 0x20-byte payload integrity.
