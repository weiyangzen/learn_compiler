# Research: sources/linux/drivers/net/ethernet/xscale/ixp46x_ts.h

## Purpose
This header defines the IXP46x time-synchronization register layout and bit masks shared by the PTP clock driver and the IXP4xx Ethernet driver. It also provides the `ixp46x_ptp_find()` interface or a disabled-build stub.

## Important APIs and Data Structures
- `struct ixp46x_ts_regs` maps the global time-sync MMIO register block, including control/event/addend, raw/system time, target time, auxiliary snapshots, and three per-channel register groups.
- `struct ixp46x_channel_ctl` maps per-Ethernet-channel timestamp control, event, Tx/Rx snapshots, and source UUID/sequence fields.
- `DEFAULT_ADDEND` and `TICKS_NS_SHIFT` define the base frequency adjustment and conversion between hardware ticks and nanoseconds.
- Bit masks such as `TSER_SNM`, `TSER_SNS`, `TTIPEND`, `MASTER_MODE`, `TIMESTAMP_ALL`, `TX_SNAPSHOT_LOCKED`, and `RX_SNAPSHOT_LOCKED` are used by both PTP event handling and Ethernet timestamping.
- `ixp46x_ptp_find()` returns the mapped timestamp registers and PHC index when PTP support is enabled.

## Control Flow
When `CONFIG_PTP_1588_CLOCK_IXP46X` is enabled, this header declares the exported function implemented by `ptp_ixp46x.c`. Otherwise it provides an inline stub that reports no device and sets the PHC index to `-1`. Ethernet timestamp setup and ethtool timestamp-info paths call this interface to discover hardware timestamp capability.

## Dependencies
The header depends on Linux integer types and I/O annotations through including C files. It uses `IS_ENABLED(CONFIG_PTP_1588_CLOCK_IXP46X)` to select the real declaration versus stub. Register layout consumers must use raw MMIO access consistent with the hardware layout.

## Integration Points
`ptp_ixp46x.c` owns and registers the PTP clock and implements `ixp46x_ptp_find()`. `ixp4xx_eth.c` includes this header to configure per-port timestamp channels and to report PHC information through ethtool. The Makefile deliberately orders the PTP object before Ethernet when PTP support is enabled.

## Risks
The disabled stub assigns through `*regs` even though the parameter is a pointer to the register type rather than a pointer-to-pointer, which is type-sensitive and should be treated carefully if the signature changes. Register struct layout must match hardware offsets exactly; adding fields or changing types would break MMIO access. Tick-to-nanosecond conversion is fixed by `TICKS_NS_SHIFT`, so both producer and consumer must agree.

## Test and Build Signals
Build tests should cover PTP enabled and disabled configurations to validate the real declaration and inline stub paths. Runtime signals include successful PHC index discovery in `ixp4xx_eth.c` and external timestamp events from `ptp_ixp46x.c`. No standalone runtime behavior exists in this header.
