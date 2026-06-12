# Research: sources/linux/drivers/mailbox/qcom-apcs-ipc-mailbox.c

## Purpose
`qcom-apcs-ipc-mailbox.c` implements the Qualcomm APCS IPC mailbox controller. It exposes 32 simple bit channels that trigger remote interrupts by writing a bit to an SoC-specific APCS IPC register.

## Important APIs/data structures
`struct qcom_apcs_ipc` embeds the mailbox controller, 32 channels, regmap, IPC register offset, and optional child clock platform device. `struct qcom_apcs_ipc_data` provides the register offset and optional clock-controller child driver name for each compatible. The only mailbox op is `qcom_apcs_ipc_send_data()`.

## Control flow
Probe allocates state, maps the MMIO resource, wraps it in a regmap, loads match data, stores the SoC offset, and initializes each channel's `con_priv` to its bit index. It registers the 32-channel mailbox controller. If match data names a clock driver, probe optionally finds a `clock-controller` child node and registers a platform child device. Send obtains the channel bit index and writes `BIT(idx)` to the configured offset with `regmap_write()`. Remove unregisters the optional clock device.

## Dependencies
The driver depends on OF platform matching, regmap MMIO, mailbox controller registration, and optional child platform-device registration for APCS clocks.

## Integration points
It uses default index-based mailbox translation. Compatible data covers multiple Qualcomm APCS global blocks and related APSS shared blocks. It is registered with `postcore_initcall()` for early availability.

## Risks
There is no receive path or txdone callback; clients must treat sends as fire-and-forget with framework ACK mode. The channel number maps directly to an IPC bit, so DT mailbox indices must match the remote processor contract. Optional clock child registration failure is logged but does not fail mailbox probe.

## Test/build signals
Signals include successful regmap initialization, 32-channel registration, bit write to the correct SoC offset, optional clock child creation, and no expectation of RX or hardware completion interrupts.
