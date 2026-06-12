# Research: sources/linux/drivers/rpmsg/qcom_glink_rpm.c

## Purpose
This file implements the Qualcomm GLINK RPM transport, binding the generic GLINK native protocol layer to RPM message RAM, an IRQ line, and a mailbox kick. It is a platform driver for `qcom,glink-rpm` devices and exposes RX/TX pipe operations to `qcom_glink_native_probe()`.

## Important APIs and data structures
Key structures are `struct glink_rpm`, `struct glink_rpm_pipe`, `struct rpm_toc`, and `struct rpm_toc_entry`. `glink_rpm_pipe` embeds `struct qcom_glink_pipe` and stores MMIO pointers for `tail`, `head`, and `fifo`. The RPM TOC constants identify AP-to-RPM and RPM-to-AP FIFOs in message RAM. Exported module entry points are through the platform driver; the main internal operations are `glink_rpm_rx_avail()`, `glink_rpm_rx_peek()`, `glink_rpm_rx_advance()`, `glink_rpm_tx_avail()`, `glink_rpm_tx_write()`, and `glink_rpm_tx_kick()`.

## Control flow
Probe maps the `qcom,rpm-msg-ram` phandle, parses the TOC at the end of the memory region, requests the IRQ with `IRQF_NO_AUTOEN`, obtains mailbox channel 0, wires pipe callbacks, resets TX head and RX tail, calls `qcom_glink_native_probe()`, saves driver data, then enables the IRQ. RX interrupts call `qcom_glink_native_rx()`. TX writes copy header and data into the circular MMIO FIFO, including padding to maintain alignment, then update the head. TX kick sends and completes a mailbox message. Remove disables the IRQ, removes the native GLINK instance, and frees the mailbox channel.

## Dependencies
The file depends on platform device probing, OF address and IRQ helpers, MMIO accessors, mailbox client APIs, and GLINK native internals from `qcom_glink_native.h`. It uses `rpmsg_internal.h` for rpmsg bus integration indirectly through the GLINK layer.

## Integration points
The main integration point is `qcom_glink_native_probe(dev, 0, rx_pipe, tx_pipe, true)`, which consumes the transport-specific pipe callbacks. Device tree provides the compatible string, message RAM phandle, interrupt, and mailbox. Runtime integration with the remote RPM occurs through shared message RAM and IPC mailbox signaling.

## Risks
TOC parsing trusts valid layout after bounds checks, so incorrect firmware-provided offsets can prevent transport startup. FIFO access assumes word-oriented MMIO copies and GLINK header alignment. `glink_rpm_tx_avail()` does not subtract a reserved empty slot in the same way as the SMEM transport, so correctness relies on the RPM native protocol and FIFO conventions. IRQ enablement happens only after native setup, so early remote messages before enablement depend on interrupt state and FIFO persistence.

## Test and build signals
Build coverage requires the Qualcomm GLINK RPM platform driver and its dependencies. Useful signals are successful probe logs, absence of TOC validation errors, successful mailbox acquisition, GLINK channel discovery above this transport, and suspend/resume behavior because the IRQ is requested with `IRQF_NO_SUSPEND`.
