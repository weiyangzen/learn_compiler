# Research: sources/linux/drivers/mailbox/mailbox-xgene-slimpro.c

## Purpose
`mailbox-xgene-slimpro.c` implements the AppliedMicro X-Gene SLIMpro mailbox controller. It exposes up to eight doorbell-style mailbox channels, each with independent registers and IRQs, for communication with the SLIMpro management processor.

## Important APIs/data structures
`struct slimpro_mbox` contains the mailbox controller, the channel-private `struct slimpro_mbox_chan` array, and the framework channel array. `struct slimpro_mbox_chan` stores device, framework channel pointer, per-channel MMIO register base, IRQ number, and a three-word RX message buffer. The main callbacks are `slimpro_mbox_send_data`, `slimpro_mbox_startup`, and `slimpro_mbox_shutdown`.

## Control flow
Probe maps the controller resource and iterates channel indices while IRQs are available. For each channel it derives the register window at `base + i * MBOX_REG_SET_OFFSET`, records the IRQ, and attaches channel-private data. It then registers the controller with `txdone_irq = true`. Startup requests the channel IRQ, clears pending ACK/available bits, and unmasks status interrupts. TX writes data words to output data registers and the command word to `REG_DB_OUT`. The IRQ checks the ACK bit first and calls `mbox_chan_txdone()`, then checks the available bit, reads the incoming three-word message, clears the bit, and calls `mbox_chan_received_data()`.

## Dependencies
The driver depends on platform devices, optional OF or ACPI matching, MMIO accessors, IRQ handling, and the mailbox controller framework. It uses `subsys_initcall()` so the controller is available early.

## Integration points
Clients receive and transmit raw three-word messages through mailbox APIs. The controller is matched through `apm,xgene-slimpro-mbox` or ACPI ID `APMC0D01`.

## Risks
Only channels with contiguous IRQ resources from index zero are registered. The driver assumes the message pointer passed to send is at least three `u32` values. IRQ startup uses devm IRQ allocation but explicitly frees it in shutdown, so double-free prevention relies on matching framework channel lifecycle.

## Test/build signals
Build signals include ACPI and OF table coverage. Runtime signals are registration count matching IRQ resources, successful per-channel IRQ request, ACK-driven txdone, RX callback with three-word payloads, and clean interrupt masking on shutdown.
