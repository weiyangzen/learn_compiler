# Research: sources/linux/drivers/mailbox/armada-37xx-rwtm-mailbox.c

## Purpose
This driver exposes the Armada 37xx rWTM BIU mailbox as a single Linux mailbox channel. It sends commands and 16 argument words to the secure processor and returns the secure processor's status words to mailbox clients.

## Important APIs/Data Structures
- `struct a37xx_mbox` stores the device, `mbox_controller`, MMIO base, and IRQ.
- `struct armada_37xx_rwtm_tx_msg` and `struct armada_37xx_rwtm_rx_msg` are the external message formats included from `linux/armada-37xx-rwtm-mailbox.h`.
- `a37xx_mbox_ops` provides `send_data`, `startup`, and `shutdown`.
- Register macros cover command parameters, command trigger, return status, per-status words, FIFO status, and host interrupt control.

## Control Flow
Probe allocates one channel, maps the register resource, reads the IRQ, initializes the controller with `txdone_irq = true`, and registers it. Startup requests the IRQ and unmasks command-complete and queue-full interrupt sources. Send validates the data pointer, warns if the secure processor is not ready, rejects a full FIFO, writes 16 argument words, and writes the command register. The IRQ handler reads pending bits, receives status data on command completion, reports secure-processor queue-full conditions, clears the interrupt bits, and marks the channel done. Shutdown masks the interrupt sources and frees the IRQ.

## Dependencies
The driver depends on platform MMIO, one interrupt, OF compatible `marvell,armada-3700-rwtm-mailbox`, the mailbox framework, and the Armada-specific public mailbox message header.

## Integration Points
Clients bind to the single mailbox channel and pass the Armada rWTM transmit message type. Completion data is delivered synchronously from the IRQ path using the matching receive structure. The driver does not implement custom OF translation because the hardware has one channel.

## Risks
The command FIFO accepts only four queued commands, so callers can see `-EBUSY`. Startup uses devm IRQ allocation and explicitly frees it on shutdown, so mismatched startup/shutdown behavior would be visible. Secure processor not-ready is only a warning; the command is still written unless the FIFO is full.

## Test/Build Signals
Build should validate the external message header and single-channel mailbox registration. Runtime signals include successful probe, IRQ request/unmask during startup, `mbox_chan_txdone()` after command completion, correct population of 16 status words, and rejection of sends when FIFO count reaches its maximum.
