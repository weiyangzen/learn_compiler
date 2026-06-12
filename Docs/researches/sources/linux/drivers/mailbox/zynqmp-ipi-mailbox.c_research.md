# Research: sources/linux/drivers/mailbox/zynqmp-ipi-mailbox.c

## Purpose
This file implements the Xilinx ZynqMP and Versal IPI mailbox driver. It exposes each remote IPI child as a two-channel mailbox, with TX and RX channels backed by firmware calls and optional shared message buffers.

## Important APIs/Data Structures
`struct zynqmp_ipi_pdata` represents the local IPI agent, interrupt mode, and flexible array of remote mailboxes. `struct zynqmp_ipi_mbox` represents a remote endpoint and embeds an `mbox_controller`. `struct zynqmp_ipi_mchan` stores per-channel request/response buffers, sizes, open state, and channel type. Firmware calls are centralized in `zynqmp_ipi_fw_call()`, using SMC or HVC IDs such as `SMC_IPI_MAILBOX_OPEN`, `NOTIFY`, `ACK`, and IRQ enable/disable.

## Control Flow
`zynqmp_ipi_probe()` counts child mailbox nodes, reads the local IPI ID, selects the setup function from compatible data, probes each child, then requests either SGI or platform IRQ handling. Child probe registers a synthetic mailbox device, reads the remote IPI ID, maps buffers with the compatible-specific setup function, creates two mailbox channels, and registers the controller. TX sends copy request data and notify firmware; RX sends copy response data and ACK firmware. Interrupts poll status for each remote mailbox and deliver received request buffers.

## Dependencies
The file depends on ARM SMCCC, platform/OF helpers, IRQ domains, percpu IRQs, CPU hotplug, mailbox framework, and `linux/mailbox/zynqmp-ipi-message.h`.

## Integration Points
Compatible strings select classic ZynqMP buffer regions or Versal message-buffer derivation. Device tree child nodes provide `xlnx,ipi-id` and buffer resources. Mailbox clients select TX or RX through one phandle cell.

## Risks
The driver’s correctness depends on firmware status semantics and buffer layout. SGI setup stores one `pdata` pointer per CPU and must be cleaned up with CPU hotplug state. The local source shows duplicated code and likely brace imbalance in `zynqmp_ipi_last_tx_done()` and `zynqmp_ipi_setup()`, which is a serious build risk in this subset.

## Test/Build Signals
Build requires ARM SMCCC and mailbox support. Runtime validation should cover child device registration, mailbox controller registration, SMC/HVC open/release success, SGI versus SPI IRQ paths, TX poll completion via `tx_poll_period`, and message copy size checks for both buffered and bufferless configurations.
