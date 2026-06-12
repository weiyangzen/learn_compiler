# Research: sources/linux/drivers/net/wireless/ath/carl9170/Kconfig

## Purpose
This Kconfig file defines build-time options for the carl9170 USB wireless driver and optional features such as LEDs, debugfs, WPS push-button input, and hardware RNG support.

## Important APIs/Data Structures
- `config CARL9170` is the primary tristate for "Linux Community AR9170 802.11n USB support".
- `CARL9170` depends on `USB` and `MAC80211`, and selects `ATH_COMMON`, `FW_LOADER`, and `CRC32`.
- `config CARL9170_LEDS` enables SoftLED support, defaults to `y`, and depends on `CARL9170` plus `MAC80211_LEDS`.
- `config CARL9170_DEBUGFS` enables debugfs exports when `DEBUG_FS` and `MAC80211_DEBUGFS` are available.
- `config CARL9170_WPC` is a hidden boolean for WPS push-button control, depending on `CARL9170` and compatible `INPUT` availability.
- `config CARL9170_HWRNG` enables the driver RNG when `HW_RANDOM` is built-in or matches the driver.

## Control Flow
There is no runtime control flow. Build configuration selects whether the driver is built and which conditional code blocks are compiled.

## Dependencies
- Depends on kernel USB and mac80211 infrastructure.
- Selects common Atheros support, firmware loading, and CRC32 support.
- Optional features depend on LED, debugfs, input, and hwrng kernel subsystems.

## Integration Points
- The selected symbols control conditional sections in `carl9170.h` and other carl9170 source files.
- `CARL9170` feeds the local Makefile, which builds `carl9170.o`.
- The help text documents the required firmware file `carl9170-1.fw`.

## Risks
- Firmware is mandatory at runtime; enabling the driver without deploying `carl9170-1.fw` will still build but not operate.
- `CARL9170_HWRNG` includes a security warning because RNG output can be observed on the USB transport.
- Optional symbols can create build matrix gaps, especially debugfs, LED, input, and hwrng combinations.

## Test/Build Signals
- Build signals include `CONFIG_CARL9170=m` or `y`, plus separate builds with `CARL9170_LEDS`, `CARL9170_DEBUGFS`, `CARL9170_WPC`, and `CARL9170_HWRNG`.
- Runtime signals include successful firmware loading, USB device probe, mac80211 registration, LED/input/debugfs availability when configured, and no missing selected dependency errors.
