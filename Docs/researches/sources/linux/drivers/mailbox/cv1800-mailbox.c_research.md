# Research: sources/linux/drivers/mailbox/cv1800-mailbox.c

## Purpose
This driver implements the Sophgo CV1800B mailbox controller with eight channels and fixed 8-byte messages. It uses context memory for payloads and bit registers for per-channel interrupt signaling.

## Important APIs/Data Structures
- `struct cv1800_mbox` stores the mailbox controller, eight channel private records, channel array, pending content pointers, MMIO base, and receive ID.
- `struct cv1800_mbox_chan_priv` stores channel index and target CPU for a client.
- `cv1800_mbox_chan_ops` implements send and polling last-tx-done.
- `cv1800_mbox_xlate()` consumes two mailbox cells: channel index and CPU.

## Control Flow
Probe maps the MMIO resource, initializes eight channels, installs custom OF translation, requests a threaded IRQ, and registers the controller. OF translation validates the channel index and stores the target CPU in channel private data. Send copies 8 bytes into the channel context slot, clears pending state for the target CPU, enables the channel bit, and writes the global set register to notify the peer. The hard IRQ reads set bits for the receive CPU, records the context pointer, clears the interrupt, disables that channel's receive enable bit, and wakes the thread. The thread copies the 8-byte message from recorded context pointers and delivers it to clients. Last-tx-done checks whether the target CPU enable bit has cleared.

## Dependencies
The driver depends on platform MMIO, a threaded IRQ, mailbox controller APIs, OF compatible `sophgo,cv1800b-mailbox`, and simple byte/64-bit MMIO accessors.

## Integration Points
Clients select channel and remote CPU through mailbox cells. The driver returns a `u64`-sized payload pointer to clients and uses polling for TX completion. There are no startup/shutdown callbacks, so channel activation is implicit in send/receive state.

## Risks
Only the channel index is bounds checked in OF translation; CPU values are trusted. The threaded ISR stores a stack-local `u64 msg` address into `mbox_chan_received_data()`, relying on mailbox clients to consume synchronously. The hard IRQ writes `~valid` to an 8-bit enable register, which depends on byte-width semantics. Concurrent messages on the same channel can overwrite `content[i]` before the thread runs.

## Test/Build Signals
Build should validate threaded IRQ registration and OF translation. Runtime tests should cover all eight channels, CPU mailbox-cell combinations, 8-byte payload integrity, txdone polling from enable bits, repeated interrupts before thread completion, and invalid channel rejection.
