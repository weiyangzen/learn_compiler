# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723com/phy_common.h

## Purpose
This header declares shared RTL8723 PHY/RF helpers and defines the software channel-command representation used by chip-specific channel-switch logic.

## Important APIs/Data Structures
- `RT_CANNOT_IO(hw)` currently expands to `false`.
- `enum swchnlcmd_id` enumerates channel-switch command types, including end marker, TX power level, BB register write, port writes, and RF register write.
- `struct swchnlcmd` stores command ID, two parameters, and a delay.
- Prototypes cover BB register access, RF serial access, TX power index conversion, BB/RF register-definition initialization, channel command insertion, IQK matrix programming, ADDA/MAC save/restore, calibration settings, path standby, and PI mode switching.

## Control Flow
The header itself is declarative. Channel-switch builders fill arrays of `struct swchnlcmd` entries, and implementation code interprets the command ID and delay fields during channel switching.

## Dependencies
- Requires `struct ieee80211_hw`, `enum radio_path`, `enum wireless_mode`, `u32`, `u8`, `long`, and `bool` definitions from including rtlwifi/kernel headers.
- Implementations depend on RTL8723 PHY register constants and rtlwifi private structures.

## Integration Points
- Included by RTL8723BE `sw.c` for HAL BB register callbacks and by chip-specific PHY code.
- Exported functions from `phy_common.c` support both RTL8723AE and RTL8723BE.
- `struct swchnlcmd` is a contract between channel-switch command generation and execution.

## Risks
- `RT_CANNOT_IO` being a hard false means callers cannot use it for actual IO availability checks.
- The command enum name `CMDID_SET_TXPOWEROWER_LEVEL` contains a spelling error that is part of the API and must be preserved unless all users are updated.
- Header prototypes do not encode buffer lengths for register arrays, so callers must pass correct counts.

## Test/Build Signals
- Build signal: all chip-specific users compile against the shared prototypes.
- Runtime signal: channel-switch command arrays fill within bounds, BB/RF access works, and calibration helpers preserve/restore register state correctly.
