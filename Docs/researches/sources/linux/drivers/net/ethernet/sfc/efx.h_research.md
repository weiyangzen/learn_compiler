# Research: sources/linux/drivers/net/ethernet/sfc/efx.h

## Purpose
Defines the central cross-module SFC driver interface for netdev open/stop, TX/RX dispatch, queue sizing, filtering wrappers, RSS helpers, IRQ moderation, MTD hooks, device attach/detach helpers, and XDP TX.

## Important APIs/Data Structures
- Netdev entry declarations: `efx_net_open()`, `efx_net_stop()`, and `efx_hard_start_xmit()`.
- Inline TX/RX dispatch helpers call EF100-specific paths when `efx_nic_rev(efx) == EFX_REV_EF100` and common paths otherwise.
- Queue sizing macros define RX/TX minimum and maximum entries.
- Filter wrapper inlines call NIC-type filter operations.
- Helpers expose RSS context activity, IRQ moderation, software stats, MTD operations, VF BAR sizing, attach/detach, lock assertions, and XDP TX.

## Control Flow
Most executable logic is inline dispatch. `efx_enqueue_skb()` chooses EF100 enqueue or common enqueue by NIC revision. `efx_rx_flush_packet()` and `efx_rx_buf_hash_valid()` similarly dispatch EF100-specific versus common RX processing. Filter wrappers forward to `efx->type` operation tables.

## Dependencies
- Includes `net_driver.h`, EF100 RX/TX headers, `efx_common.h`, and `filter.h`.
- Relies on NIC type callbacks and core driver structures defined in other local headers.

## Integration Points
- Included broadly by core, channel, ethtool, SR-IOV, RX, TX, and NIC implementation files.
- Provides the compatibility layer between common SFC code and EF100-specific datapath differences.
- Exposes MTD stubs when `CONFIG_SFC_MTD` is disabled.

## Risks
- Inline revision dispatch is performance-sensitive and correctness-critical; missing a new NIC revision path could call incompatible descriptor logic.
- Queue size macros affect ethtool ring settings, channel allocation, and queue stop thresholds.
- Filter wrappers assume NIC type callbacks are valid and consistently implemented.

## Test/Build Signals
- Build coverage across many translation units quickly catches signature drift.
- Runtime tests for both EF100 and non-EF100 devices are needed because the key RX/TX dispatch branches differ by revision.
