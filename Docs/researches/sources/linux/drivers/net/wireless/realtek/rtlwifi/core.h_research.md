# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/core.h

## Purpose
`core.h` declares the public core interface shared by rtlwifi transport and hardware-specific modules. It also defines dynamic initial gain (DIG) constants and enums used by PHY/radio management.

## Important APIs/Data Structures
- `RTL_SUPPORTED_FILTERS` declares the mac80211 receive filter bits this driver supports.
- DIG threshold macros define RSSI, false-alarm, max/min gain, AP gain, and backoff limits.
- `enum cck_packet_detection_threshold`, `enum dm_dig_ext_port_alg_e`, and `enum dm_dig_connect_e` describe DIG/CCK state-machine phases.
- `extern const struct ieee80211_ops rtl_ops` exports the mac80211 callback table from `core.c`.
- Function prototypes expose firmware callbacks, register-delay helpers, command-packet sending, Bluetooth status fallback, DIG initialization, and beacon work callback.

## Control Flow
The header has no runtime flow. It enables other compilation units to bind into the core by referencing `rtl_ops` and by calling helper routines exported from `core.c`.

## Dependencies
The prototypes reference `struct ieee80211_hw`, `struct firmware`, `struct sk_buff`, `struct work_struct`, and `enum radio_path`, which come from kernel wireless headers and rtlwifi shared headers included before or through `wifi.h`.

## Integration Points
- Transport probe code passes `rtl_ops` to `ieee80211_alloc_hw()`.
- Hardware initialization and PHY code use `rtl_dm_diginit()` and DIG enum values.
- Firmware-loading code uses `rtl_fw_cb()` and `rtl_wowlan_fw_cb()` as callbacks to `request_firmware_nowait()` style APIs.
- Beacon update work in transport code can call `rtl_update_beacon_work_callback()`.

## Risks
- The header exposes core functions but does not enforce transport constraints; `rtl_cmd_send_packet()` is declared generically even though the implementation uses PCI ring structures.
- DIG thresholds are fixed macros; hardware-specific code must override behavior elsewhere if a chipset needs different values.

## Test/Build Signals
- Compile failures here generally show mismatched kernel API signatures, missing type declarations from include order, or drift in `rtl_ops` callback prototypes.
- A successful build confirms all declarations match their implementations in `core.c`.
