# Research: sources/linux/drivers/mailbox/stm32-ipcc.c

## Purpose
`stm32-ipcc.c` implements the STM32 IPCC mailbox controller. It exposes hardware channels between two processors, uses separate RX and TX IRQs, and supports wakeup and suspend/resume register restoration.

## Important APIs/data structures
`struct stm32_ipcc` stores the embedded controller, base and per-processor register pointers, clock, spinlock, RX/TX IRQs, processor ID, channel count, and saved control/mask registers. Ops are `stm32_ipcc_send_data`, `stm32_ipcc_startup`, and `stm32_ipcc_shutdown`.

## Control flow
Probe reads `st,proc-id`, maps registers, gets and temporarily enables the clock, requests named `rx` and `tx` threaded IRQs, masks all RX/TX channel interrupts, enables RX/TX interrupt generation, optionally configures wake IRQ, reads hardware channel count, allocates channels with numeric private IDs, registers a txdone-IRQ controller, logs revision, and disables the clock. Startup enables the clock and unmasks RX for the channel. Sending marks the channel occupied using `XSCR` and unmasks the TX-free interrupt. RX IRQ reads the other processor's occupied status, filters unmasked RX bits, calls `mbox_chan_received_data()`, and clears the RX bit. TX IRQ finds unmasked channels that are now free, masks TX-free interrupt for each, and calls `mbox_chan_txdone()`. Shutdown masks RX/TX for the channel and disables the clock.

## Dependencies
The driver depends on DT properties, named IRQs, clocks, wake IRQ helpers, MMIO access, bitfield helpers, and mailbox controller APIs.

## Integration points
It matches `st,stm32mp1-ipcc`, uses default index-based mailbox channels, and integrates with system sleep through `SIMPLE_DEV_PM_OPS` saving `XMR` and `XCR`.

## Risks
Clock enable/disable happens per channel startup/shutdown, so multiple active channels rely on clock framework reference counting. RX payload is a pure event with no data pointer. Correct processor offset calculation depends on `proc_id` being only 0 or 1.

## Test/build signals
Signals include valid `st,proc-id`, IRQ request success, revision/channel count log, wakeup-source setup when present, RX event delivery, TX-free txdone interrupt, and suspend/resume restoring mask/control registers.
