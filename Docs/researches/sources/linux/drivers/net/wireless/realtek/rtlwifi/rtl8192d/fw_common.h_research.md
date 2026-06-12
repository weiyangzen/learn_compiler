# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/fw_common.h

## Purpose
This header defines common RTL8192D firmware constants, firmware-header extraction helpers, H2C rate-mask layout, and firmware-management prototypes.

## Important APIs/Data Structures
Important macros include `FW_8192D_START_ADDRESS`, `FW_8192D_PAGE_SIZE`, `FW_8192D_POLLING_TIMEOUT_COUNT`, and `IS_FW_HEADER_EXIST`. Header field readers extract signature, version, and subversion from little-endian firmware bytes. `struct rtl92d_rate_mask_h2c` is the packed firmware payload for RA-mask updates, with bit masks for RA ID, rate mask, short GI, and MAC ID.

## Control Flow
The header has no runtime control flow. It standardizes how callers detect a firmware header, build a rate-mask H2C command, and call common firmware helpers.

## Dependencies
It depends on Linux endian/bitfield helpers and rtlwifi types such as `struct rtl_priv`, `struct ieee80211_hw`, and `enum version_8192d`. Its prototypes are implemented in `fw_common.c`.

## Integration Points
`rtl8192de/fw.c` uses firmware-header macros during download. `hw_common.c` uses `struct rtl92d_rate_mask_h2c` to send rate masks through `rtl92d_fill_h2c_cmd`. Join-BSS and power-mode paths use the declared H2C helper.

## Risks
Firmware header parsing assumes expected alignment and little-endian layout. Rate-mask packing must remain synchronized with firmware expectations; bitfield mask drift would cause bad RA commands. The header accepts several RTL92C/88C/92D signatures, so callers must still validate the firmware blob by device context.

## Test/Build Signals
Compilation validates the packed structure and macro use. Runtime validation is successful firmware version logging, firmware readiness, and functional rate adaptation after H2C RA-mask commands.
