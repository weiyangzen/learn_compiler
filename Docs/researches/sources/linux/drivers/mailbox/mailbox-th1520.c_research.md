# Research: sources/linux/drivers/mailbox/mailbox-th1520.c

## Purpose
`mailbox-th1520.c` implements the T-Head TH1520 mailbox IPC controller. It lets the Linux CPU communicate with remote ICU CPUs by writing fixed data registers, generating RX-data interrupts, and receiving ACKs through a magic value in `INFO7`.

## Important APIs/data structures
`struct th1520_mbox_priv` owns device state, local/remote MMIO bases, current CPU channel base, spinlock, controller, four channels, clocks, IRQ, and optional suspend context. `struct th1520_mbox_con_priv` stores each CPU channel index, local/remote communication bases, IRQ name, and associated mailbox channel. Important callbacks are `th1520_mbox_send_data`, `th1520_mbox_startup`, `th1520_mbox_shutdown`, and `th1520_mbox_xlate`.

## Control flow
Probe gets four clocks, enables them, maps the named `local`, `remote-icu0`, `remote-icu1`, and `remote-icu2` resources, derives per-CPU local bases, obtains a shared IRQ, initializes four fixed channels, initializes generic masks/clear state, and registers the controller with IRQ txdone. The xlate path accepts one cell for the remote CPU channel and rejects self-channel zero. Startup clears local and remote data/generate registers, unmasks the channel bit, and requests the shared IRQ. Send writes seven data words to the remote `INFO0` to `INFO6` area and sets the remote RX-data generate bit. The ISR checks the mapped status bit, clears it, receives nonzero `INFO0` payloads, writes ACK magic remotely, and calls `mbox_chan_received_data()`. If local `INFO7` contains ACK magic, it clears it and calls `mbox_chan_txdone()`.

## Dependencies
The driver depends on platform/OF probing, named MMIO resources, four clocks, shared IRQ support, mailbox controller APIs, and optional system/runtime PM.

## Integration points
Mailbox clients use a one-cell phandle selecting the remote CPU. Runtime PM disables all clocks, system PM saves and restores interrupt masks, and completion integrates through `mbox_chan_txdone()`.

## Risks
Payload size is fixed to seven 32-bit words and the code assumes client buffers are large enough. Shared IRQ handling requests and frees the IRQ per channel, so reference ordering during multi-channel startup/shutdown matters. CPU1/CPU2 have polling ACK behavior encoded in the ISR, which is platform-specific.

## Test/build signals
Signals include successful named-resource and clock acquisition, valid DT cells, no self-channel allocation, per-channel IRQ request success, bidirectional data plus ACK completion, and suspend/resume preserving interrupt masks.
