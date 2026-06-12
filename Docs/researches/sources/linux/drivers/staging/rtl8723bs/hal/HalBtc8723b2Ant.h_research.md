# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalBtc8723b2Ant.h

## Purpose
Defines the public interface and private state layout for RTL8723B two-antenna Bluetooth coexistence. It gives the policy implementation the BT-info bit definitions, coexistence algorithm IDs, BT status IDs, RSSI tolerance, state structures, and notify-function prototypes used by the coexistence wrapper.

## Important APIs and Data Structures
`struct coex_dm_8723b_2ant` stores desired and previous coexistence-DM settings, including BT power reduction, firmware DAC swing, ignore-WLAN activity, PS-TDMA parameters, RF shrink, low-penalty RA, DAC/AGC state, coexistence table values, algorithm IDs, Wi-Fi channel info, and antenna-register recovery data. `struct coex_sta_8723b_2ant` stores dynamic station state: profile existence flags, IPS/LPS flags, priority counters, BT RSSI, BT info C2H buffers/counters, retry count, inquiry/page state, and previous RSSI state. The exported `EXhalbtc8723b2ant_*` functions are called by `hal_btcoex.c`.

## Control Flow
The header itself has no executable control flow. It defines the contract used by `HalBtc8723b2Ant.c`: wrapper notifications enter through the exported functions, which then update the `coex_sta` and `coex_dm` state machines and program hardware/firmware.

## Dependencies
It assumes kernel-style integer and bit macros (`u8`, `u32`, `bool`, `BIT0` to `BIT7`) are already available through `Mp_Precomp.h` or related driver headers. The prototypes depend on `struct btc_coexist`, defined in `HalBtcOutSrc.h`.

## Integration Points
`Mp_Precomp.h` includes this header so both the wrapper and two-antenna implementation can share declarations. `hal_btcoex.c` calls these prototypes when board information reports two BT-DM antennas. The profile bit definitions are consumed when parsing BT info C2H payload byte 1.

## Risks
There is no include guard in this file, unlike many other headers in the group, so it relies on existing include order or single inclusion. The state structures expose many tightly coupled previous/current fields; adding new policy behavior without maintaining both sides can break force/normal execution suppression. Array sizes such as `btInfoC2h[BT_INFO_SRC_8723B_2ANT_MAX][10]` must match C2H payload handling.

## Test and Build Signals
Build signals are clean compilation of files including `Mp_Precomp.h` and no duplicate-definition problems from repeated inclusion. Runtime signals are correct BT profile decoding, stable state transitions across IPS/LPS/media notifications, and no out-of-bounds C2H copies for the supported BT-info length.
