# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk.h

## Purpose

`rtw8852b_rfk.h` declares the RTL8852B RF calibration interface. It is the public contract from chip orchestration code to the RFK implementation in `rtw8852b_rfk.c`.

## Important APIs and Data Structures

The declared entry points cover RCK, DACK, IQK, RX DCK, DPK initialization/calibration/tracking, TSSI setup and scan handling, scan notifications, RF channel programming, MCC channel bookkeeping, and channel-context RFK callbacks.

All APIs operate on `struct rtw89_dev *` and most take `enum rtw89_phy_idx` and/or `enum rtw89_chanctx_idx`, reflecting DBCC/MCC-aware calibration. `rtw8852b_set_channel_rf()` additionally takes `const struct rtw89_chan *`.

## Control Flow

There is no code flow in the header. The control-flow contract is that `rtw8852b.c` calls these routines from chip ops: initial RFK runs during chip initialization, channel RFK runs around channel changes, scan notifications adjust TSSI/default TXAGC behavior, tracking runs periodically, and channel-context callbacks handle MCC state transitions.

## Dependencies

The header includes `core.h` for `rtw89_dev`, channel, PHY, and channel-context types. It depends on `rtw8852b_rfk.c` providing matching definitions.

## Integration Points

The primary integration point is the RTL8852B chip ops table in `rtw8852b.c`, which wires these functions into generic rtw89 RFK lifecycle hooks. The API also integrates with channel management through `struct rtw89_chan`, MCC bookkeeping through channel-context indexes, and coexistence through RFK functions that notify BTC internally.

## Risks

The prototypes expose hardware-calibration sequencing to callers. If call order changes, callers can run IQK/TSSI/DPK before prerequisite DACK/RCK state exists, or run calibrations against the wrong PHY/channel context.

Because all functions mutate device hardware state through `rtw89_dev`, missing locking or scheduler quiescing must be handled by the implementation/caller contract rather than this header.

## Test and Build Signals

Build signals are prototype/definition agreement between this header and `rtw8852b_rfk.c`, plus successful use from `rtw8852b.c`. Runtime signals include RFK debug traces for RCK, DACK, IQK, RX DCK, TSSI, DPK, DPK tracking, scan start/stop, RF channel updates, and MCC start/stop paths.
