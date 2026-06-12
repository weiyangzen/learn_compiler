# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/phy.h

## Purpose
This header declares RTL8192SE PHY constants, channel-switch command structures, hardware version enums, baseband configuration types, firmware-version access, and the exported PHY/RF operation surface.

## Important APIs and Data Structures
- `enum version_8192s` identifies A/B/C cut hardware variants.
- `enum swchnlcmd_id` and `struct swchnlcmd` describe staged channel-switch commands.
- `enum baseband_config_type` selects PHY-register or AGC-table programming.
- `hal_get_firmwareversion(rtlpriv)` reads the parsed firmware version from `rtlhal.pfirmware`.
- Exported functions cover BB/RF query/set, scan backup, bandwidth, channel switch, RF power state, MAC/BB/RF config, original-register capture, TX power, firmware commands, EPHY switching, beacon programming, and per-path RF config.

## Control Flow
The header has no runtime control flow. Its command structures and enums are interpreted by `phy.c`, especially during channel switching and configuration.

## Dependencies
It depends on `struct rt_firmware` from `fw.h`, firmware command enums from `def.h`, mac80211 channel types, and rtlwifi RF path/power-state types made available by includers.

## Integration Points
`phy.c` implements this interface. `hw.c` relies on it for initialization, RF power, TX power, and beacon programming. `dm.c` relies on it for firmware commands and dynamic TX power updates.

## Risks
The firmware-version macro assumes `rtlhal.pfirmware` is allocated and typed as `struct rt_firmware`. Channel command limits are fixed-size arrays in `phy.c`; adding channel steps must respect `MAX_PRECMD_CNT`, `MAX_RFDEPENDCMD_CNT`, and `MAX_POSTCMD_CNT`. Function signatures are used by HAL callbacks, so changes affect driver registration.

## Test and Build Signals
Build validation is matching definitions in `phy.c` and successful inclusion by `hw.c` and `dm.c`. Runtime validation includes firmware-version checks, BB/RF register access, channel/bandwidth switching, RF power transitions, and TX power updates.
