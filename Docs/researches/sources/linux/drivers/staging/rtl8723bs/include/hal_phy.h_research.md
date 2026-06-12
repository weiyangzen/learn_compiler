# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_phy.h

## Purpose
Defines common PHY-layer identifiers for RF path selection, wireless modes, antenna detection, and software channel-switch command descriptors.

## Important APIs/Data Structures
Important enums include RF type identifiers (`RF_8225`, `RF_8256`, `RF_8258`, `RF_6052`), `enum rf_path` with `RF_PATH_A` and `RF_PATH_B`, `enum wireless_mode`, and `enum SwChnlCmdID`. `struct SwChnlCmd` describes a channel-switch operation with command ID, two parameters, and delay in milliseconds. Antenna detection macros test `GET_HAL_DATA(adapter)->AntDetection` for single-tone and RSSI support.

## Control Flow
PHY configuration code can build a sequence of `SwChnlCmd` entries and interpret them as set-power, BB write, port write, or RF write operations. The flow is declarative in this header: command IDs identify the operation and `msDelay` provides pacing between hardware writes.

## Dependencies
Depends on `BIT0`, `BIT1`, `GET_HAL_DATA`, and driver integer aliases. It is consumed by 8723B PHY configuration in `hal_phy_cfg.h` and by RF configuration in `rtl8723b_rf.h`.

## Integration Points
Provides the common identifiers passed into HAL RF/BB accessor wrappers from `hal_intf.h` and 8723B-specific PHY APIs. Wireless-mode flags are used by rate and MLME code to map B/G/N capability to hardware behavior.

## Risks
The antenna macros assume `GET_HAL_DATA` exposes an `AntDetection` field and that the adapter is initialized. `SwChnlCmd` is generic and unvalidated; wrong command IDs or parameter meanings can write incorrect registers.

## Test/Build Signals
Compile-time signals come from successful inclusion with HAL data definitions. Runtime signals include correct channel switching, RF path selection, and antenna-detection behavior during scan/join.
