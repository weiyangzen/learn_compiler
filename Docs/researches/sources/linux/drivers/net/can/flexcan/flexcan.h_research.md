# Research: sources/linux/drivers/net/can/flexcan/flexcan.h

## Purpose
`flexcan.h` is the shared internal header for the FlexCAN driver. It defines hardware feature/quirk bits, the driver's private state structure, stop-mode metadata, the exported ethtool ops declaration, and small helper predicates used by the core and ethtool implementation.

## Important APIs/Data Structures
- `FLEXCAN_QUIRK_*` bit definitions describe hardware behavior or required driver policy: broken warning/passive interrupts, disabled masks, endian defaults, RX FIFO/mailbox support, CAN FD support, ECC, stop-mode mechanism, mailbox count, secondary IRQ topology, and RTR capability.
- `struct flexcan_devtype_data` stores the quirk mask selected by OF/platform matching.
- `struct flexcan_stop_mode` records a regmap-backed stop-mode request location for GPR-based wake handling.
- `struct flexcan_priv` is the netdev-private object. It starts with `struct can_priv`, then holds RX offload state, mapped registers, TX/reserved mailboxes, mailbox geometry, RX/TX masks, saved CTRL defaults, clocks, transceiver resources, IRQs, stop-mode state, SCFW IPC handle, and endian-aware MMIO function pointers.
- `extern const struct ethtool_ops flexcan_ethtool_ops` links the core driver to `flexcan-ethtool.c`.
- Inline helpers `flexcan_supports_rx_mailbox()`, `flexcan_supports_rx_mailbox_rtr()`, `flexcan_supports_rx_fifo()`, and `flexcan_active_rx_rtr()` centralize RX capability tests.

## Control Flow
This header has no runtime entry point, but it shapes the control flow of both implementation files. `flexcan-core.c` copies matched `flexcan_devtype_data` into `flexcan_priv`, then uses quirk predicates throughout probe, RX setup, chip start, IRQ registration, stop-mode setup, and CAN FD validation. `flexcan-ethtool.c` uses the same helpers to decide whether private flag writes should select FIFO or mailbox mode.

The key branch modeled here is RX path selection. A device may support FIFO, mailbox RX, and optionally mailbox RTR. `FLEXCAN_QUIRK_USE_RX_MAILBOX` records the active mode. `flexcan_active_rx_rtr()` treats FIFO as RTR-capable and mailbox mode as RTR-capable only when `FLEXCAN_QUIRK_SUPPORT_RX_MAILBOX_RTR` is also present.

## Dependencies
- Includes `<linux/can/rx-offload.h>` because `struct flexcan_priv` embeds `struct can_rx_offload`.
- Relies on forward-declared hardware structs (`struct flexcan_regs`, `struct flexcan_mb`) that are defined in `flexcan-core.c`.
- Uses kernel types and subsystems through fields: `device`, `clk`, `regulator`, `phy`, `regmap`, IRQ integers, and optional `imx_sc_ipc`.
- Assumes `struct can_priv` remains the first member of `struct flexcan_priv` for CAN netdev private data conventions.

## Integration Points
- Device-type quirk tables in `flexcan-core.c` are instances of `struct flexcan_devtype_data`.
- `flexcan-ethtool.c` mutates `priv->devtype_data.quirks`, so the quirk definitions in this header are a cross-file behavioral contract.
- Stop-mode setup functions in `flexcan-core.c` populate `struct flexcan_stop_mode` and SCFW/SCMI-related fields.
- The read/write callback pointers are initialized during probe and used for every register access in the core driver.

## Risks
- Quirk bits are dense behavioral switches; adding or reusing a bit incorrectly can silently alter probe validation, IRQ topology, PM behavior, or RX/TX register programming.
- `struct flexcan_priv` layout is externally assumed by CAN helpers via `netdev_priv()` and by internal code through embedded first-member `can_priv`.
- The header declares hardware struct pointers without definitions; changes in `flexcan-core.c` register/mailbox definitions must stay consistent with all pointer arithmetic and mailbox geometry stored here.
- RX capability helpers are simple bit tests, so inconsistent quirk combinations must be rejected elsewhere; the core currently performs some of that validation in probe.

## Test/Build Signals
- Any build of the FlexCAN driver compiles this header through both `flexcan-core.c` and `flexcan-ethtool.c`.
- Compile-time signals include missing declarations if `flexcan_ethtool_ops` or helper names drift.
- Runtime signals are indirect: correct RX FIFO/mailbox selection, ethtool `rx-rtr` behavior, CAN FD probe rejection on unsupported RX modes, correct handling of multi-IRQ devices, and successful suspend/resume stop-mode paths for quirked SoCs.
