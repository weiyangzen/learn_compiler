# Research: sources/linux/drivers/mailbox/tegra-hsp.c

## Purpose
This file implements the NVIDIA Tegra HSP mailbox controller driver. It exposes two mailbox-controller views over HSP hardware: doorbells for one-bit notifications between masters and shared mailboxes for 32-bit or 128-bit message payloads. It supports Tegra186, Tegra194, Tegra234, and Tegra264 through SoC descriptor data.

## Important APIs/Data Structures
Key driver state lives in `struct tegra_hsp`, which owns MMIO registers, two `mbox_controller` instances, interrupt masks, mailbox arrays, and the doorbell list. Doorbells use `struct tegra_hsp_doorbell`; shared mailboxes use `struct tegra_hsp_mailbox` plus `struct tegra_hsp_sm_ops` for 32-bit versus 128-bit send/receive handlers. The exported Linux-facing API is the mailbox framework via `tegra_hsp_db_ops`, `tegra_hsp_sm_ops`, `tegra_hsp_db_xlate()`, and `tegra_hsp_sm_xlate()`.

## Control Flow
`tegra_hsp_probe()` maps the HSP register block, reads `HSP_INT_DIMENSIONING`, discovers doorbell/shared IRQs, allocates mailbox channels, registers both mailbox controllers, and requests IRQs. Doorbell sends write `HSP_DB_TRIGGER`; startup enables the remote master bit on the CCPLEX doorbell. Shared mailbox sends write payload and enable EMPTY interrupts; receive-side FULL interrupts dispatch through the selected ops and call `mbox_chan_received_data()`. Resume replays startup state for already claimed channels.

## Dependencies
The file depends on the platform bus, device tree matching, `linux/mailbox_controller.h`, MMIO helpers, interrupts, power-management hooks, `soc/tegra/fuse.h`, and Tegra HSP DT binding constants.

## Integration Points
Device tree clients use mailbox phandles translated by the doorbell/shared-mailbox `of_xlate` callbacks. The driver registers as a platform driver at `core_initcall()`, so HSP mailboxes are available early for firmware and SoC service clients.

## Risks
Interrupt mask updates are shared between send paths and IRQ handlers and rely on `hsp->lock`. Doorbell startup rejects channels if silicon reports the target cannot be rung, which may affect firmware sequencing. The local source has suspicious extra braces around `tegra_hsp_shared_irq()` and `tegra_hsp_db_xlate()`, which would be a direct compile risk if not an artifact of this subset.

## Test/Build Signals
Build coverage comes from enabling the Tegra HSP mailbox driver through the mailbox subsystem and compiling this platform driver. Runtime signals are successful `devm_mbox_controller_register()` calls for both controllers, valid named IRQ discovery, and clean mailbox client traffic with txdone and receive callbacks.
