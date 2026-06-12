# Research: sources/linux/drivers/mailbox/qcom-cpucp-mbox.c

## Purpose
`qcom-cpucp-mbox.c` implements the Qualcomm APSS CPUCP mailbox for x1e80100. It provides three IPC channels between APSS and CPUCP using separate RX and TX MMIO regions.

## Important APIs/data structures
`struct qcom_cpucp_mbox` contains three channels, an embedded mailbox controller, and TX/RX MMIO bases. `channel_number()` derives the channel index from the framework channel pointer. Ops are `qcom_cpucp_mbox_startup`, `qcom_cpucp_mbox_send_data`, and `qcom_cpucp_mbox_shutdown`.

## Control flow
Probe maps RX and TX resources, clears enable/clear/map registers, requests the summary IRQ with high-trigger/no-suspend flags, maps all command bits, initializes the controller with three channels, and registers it. Startup sets the channel bit in the RX enable register. Shutdown clears that bit. Sending writes the provided `u32` command to the channel's TX command register. The IRQ handler reads a 64-bit status word, iterates set bits limited to supported channels, reads the channel command value, locks the channel to guard `chan->cl`, calls `mbox_chan_received_data()` if a client is present, clears the channel status bit, and unlocks.

## Dependencies
The driver depends on platform/OF resources, 64-bit MMIO accessors, IRQ handling, spinlocking provided by mailbox channels, and the mailbox controller framework.

## Integration points
It matches `qcom,x1e80100-cpucp-mbox`, registers through `core_initcall()`, and uses default mailbox index translation for three channels.

## Risks
RX callback passes a pointer to a stack-local `u32`; clients must consume it synchronously. No txdone is reported, so sends complete from the framework perspective by ACK mode. The handler assumes status bits beyond the three supported channels are irrelevant.

## Test/build signals
Signals include RX/TX resource mapping, IRQ request success, enable bit toggling on startup/shutdown, command writes per channel, RX callback delivery while a client is bound, and clear register writes for each status bit.
