# Research: sources/linux/drivers/net/can/flexcan/flexcan-ethtool.c

## Purpose
`flexcan-ethtool.c` provides the FlexCAN driver's ethtool operations. Its main role is to expose ring sizing information and one private feature flag, `rx-rtr`, which controls whether the active receive path can accept CAN remote transmission request frames.

## Important APIs/Data Structures
- `flexcan_priv_flags_strings` declares the ethtool private flag string table. The only flag is `rx-rtr`.
- `FLEXCAN_PRIV_FLAGS_RX_RTR` is the ethtool bit for that flag.
- `flexcan_get_ringparam()` fills RX/TX pending and max-pending values from `struct flexcan_priv`.
- `flexcan_get_priv_flags()` maps the active FlexCAN quirk state to ethtool private flags.
- `flexcan_set_priv_flags()` mutates `priv->devtype_data.quirks` to select RX mailbox or RX FIFO behavior where hardware supports alternatives.
- `flexcan_ethtool_ops` is exported for `flexcan-core.c` to install on the netdev.

## Control Flow
Ring parameter reads are passive. `flexcan_get_ringparam()` reports `rx_max_pending` and `tx_max_pending` as the detected mailbox count. For current RX mailbox mode it reports the configured offload mailbox range length; for RX FIFO mode it reports the fixed six-deep FIFO. TX pending is always one because the core driver currently supports one active TX buffer.

Private flag reads call `flexcan_active_rx_rtr()` from `flexcan.h`. If the current quirk selection can receive RTR frames, ethtool sees `rx-rtr`; otherwise the flag is clear.

Private flag writes are constrained by hardware capabilities. If users request `rx-rtr`, the driver prefers mailbox mode only when mailbox RTR is supported; otherwise it falls back to FIFO when FIFO is available; if neither helper says a better mode exists, it still sets mailbox mode. If users clear `rx-rtr`, the driver prefers mailbox mode when normal mailbox RX is supported, otherwise FIFO mode. If the computed quirk set differs while the interface is running, the write fails with `-EBUSY`; otherwise the updated quirk mask becomes the driver's new mode selection.

`flexcan_get_strings()` and `flexcan_get_sset_count()` implement the ethtool string-set plumbing for `ETH_SS_PRIV_FLAGS`. Timestamp info is delegated to `ethtool_op_get_ts_info`.

## Dependencies
- Depends on `flexcan.h` for `struct flexcan_priv`, feature quirk bits, and helper predicates such as `flexcan_supports_rx_mailbox_rtr()`.
- Depends on Linux ethtool netdev operations and SocketCAN netdev private data layout.
- Depends on `netif_running()` to reject mode changes while the hardware is active.

## Integration Points
- `flexcan-core.c` assigns `dev->ethtool_ops = &flexcan_ethtool_ops` during probe.
- The private flag directly changes `priv->devtype_data.quirks`, which later drives `flexcan_rx_offload_setup()`, `flexcan_chip_start()`, interrupt masks, RX mailbox/FIFO initialization, and CAN FD compatibility.
- User space can observe ring layout and request RTR-capable reception with standard `ethtool` private flag APIs.

## Risks
- The flag does not just toggle reporting; it changes RX mode selection, so the netdev must be down for changes that alter quirks.
- The `rx-rtr` semantics are hardware-dependent: FIFO is always RTR-capable, mailbox mode is RTR-capable only with `FLEXCAN_QUIRK_SUPPORT_RX_MAILBOX_RTR`.
- Incorrect quirk mutation here can later select a mode that conflicts with CAN FD support or mailbox layout assumptions in `flexcan-core.c`.
- Ring parameter reporting is informational only; attempts to interpret it as settable ring sizing would be misleading.

## Test/Build Signals
- Build requires `flexcan.h` and `CONFIG_ETHTOOL`-available netdev ethtool APIs from the kernel tree.
- Runtime checks include `ethtool -g canX` for RX/TX pending values and `ethtool --show-priv-flags/--set-priv-flags canX rx-rtr on|off` while the interface is down.
- Expected negative test: changing `rx-rtr` while the interface is running should return `-EBUSY` when it would change the active quirk mask.
