# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/def.h

## Purpose
This header defines RTL8192D common constants, chip-version encoding, RF operation modes, descriptor queue selectors, channel plans, PHY CCK status layout, H2C command layout, and TX power table layout.

## Important APIs/Data Structures
Important constants include maximum min-spacing density values, `RF6052_MAX_TX_PWR`, `RF6052_MAX_PATH`, RSSI/link-quality sliding-window sizes, `RT_AC_INT_MASKS`, `RX_SMOOTH_FACTOR`, channel-offset constants, and RX queue IDs. `enum version_8192d` lists 88C/92C/8723/92D chip variants and cut versions. Macros such as `GET_CVID_*`, `IS_1T1R`, `IS_1T2R`, `IS_2T2R`, `IS_92D`, and `IS_92D_*_CUT` decode version fields. Structures include `phy_sts_cck_8192d`, `h2c_cmd_8192c`, and `txpower_info`.

## Control Flow
The header has no executable flow. Runtime detection code can build a version word and use the macros to branch on IC type, normal/test chip, RF path count, manufacturer, ROM, and cut version.

## Dependencies
The header uses register interrupt-mask constants such as `IMR_VIDOK` and channel constants such as `CHANNEL_GROUP_MAX` from surrounding RTL8192D/shared includes. It also depends on Linux bit macros.

## Integration Points
RTL8192D common DM, firmware, hardware, PHY, RF, and TRX files include this header for shared version tests, queue selectors, RF operation mode, PHY-status interpretation, and TX power table dimensions.

## Risks
Version bit masks are central to selecting hardware workarounds and RF path behavior; incorrect masks can misclassify chips. `RF_TYPE_1T1R` is expressed as an inverted bit mask, so predicates must use it through the provided macros. Structures represent hardware/firmware layouts and should not be reordered casually.

## Test/Build Signals
Build coverage requires RTL8192D common code. Runtime signals include correct chip/cut/RF type logs, proper queue selector use, valid CCK PHY status parsing, and correct per-path/channel TX power table interpretation.
