# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_prueth_ptp.h

## Purpose
`icssm_prueth_ptp.h` defines shared-RAM offsets and small helpers for ICSSM PTP/time-sync state. It is the firmware memory-map contract for RX/TX timestamps, correction fields, domain settings, single-step data, clock identity, and PTP control bits.

## Important APIs/Data Structures
- Offset macros define locations for RX and TX timestamps for sync, peer delay request, and peer delay response events on both ports.
- Notification offset macros define one-byte firmware notifications for TX timestamp availability.
- Control macros include `TIMESYNC_CTRL_BG_ENABLE`, `TIMESYNC_CTRL_FORCED_2STEP`, PTP timestamp size constants, and notification masks.
- Enum values `PRUETH_PTP_SYNC`, `PRUETH_PTP_DLY_REQ`, `PRUETH_PTP_DLY_RESP`, and `PRUETH_PTP_TS_EVENTS` index event types.
- `icssm_prueth_tx_ts_offs_get()` computes a TX timestamp offset by port and event.
- `icssm_prueth_tx_ts_notify_offs_get()` computes the matching TX timestamp notification byte offset.

## Control Flow
The header has only inline offset arithmetic. The core driver uses many constants in `icssm_ptp_dram_init` to initialize correction values, rate correction factor, compare periods, domain list, relay controls, link-local tag behavior, and IPv4 UDP E2E PTP timestamping before firmware runs.

## Dependencies
Relies on Linux `BIT()` through included kernel headers from the including files. It depends on firmware using the same shared-RAM layout and on the ICSS IEP integration in `icssm_prueth.c` to initialize and exit hardware time support.

## Integration Points
Included by `icssm_prueth.h` and consumed by the core PRU Ethernet initialization. The offsets are integration points with PRU firmware and any future timestamp extraction/reporting code. The helper functions provide a stable way for host-side code to find per-port/per-event timestamp slots.

## Risks
Offset drift from firmware will silently break timestamping or corrupt adjacent shared-RAM state. The helper functions assume event indices are bounded by `PRUETH_PTP_TS_EVENTS` and port is an expected zero-based port index; callers must validate inputs. Some comments list byte sizes that are not represented by typed structs, so writes must use the correct width manually.

## Test/Build Signals
Build checks are limited to macro availability and inline function compilation. Runtime signals are successful IEP initialization, firmware PTP behavior, valid TX/RX timestamp notifications, and absence of corrupted shared-RAM control fields after `icssm_ptp_dram_init`.
