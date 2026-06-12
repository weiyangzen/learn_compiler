# Research: sources/linux/drivers/net/phy/aquantia/aquantia.h

## Purpose

This header centralizes Aquantia register definitions, shared constants, private state, statistics metadata, and cross-file function declarations used by the Aquantia PHY driver modules.

## Important APIs/Data Structures

- Register macros cover global control, firmware ID, mailbox interfaces, per-speed global configuration, LED provisioning, thermal status/provisioning, interrupt masks, SGMII statistics, and firmware fingerprint fields.
- `struct aqr107_hw_stat` describes SGMII statistic counters.
- `aqr107_hw_stats[]` and `AQR107_SGMII_STAT_SZ` define exported ethtool statistic names and widths.
- `aqr_global_cfg_regs[]` maps media speeds to global configuration registers.
- `enum aqr_rate_adaptation`, `struct aqr_global_syscfg`, and `struct aqr107_priv` hold derived interface and rate-adaptation state, firmware fingerprint, LED polarity state, and accumulated statistics.
- Declarations expose firmware, hwmon, LED, and reset-wait helpers to the implementation files.

## Control Flow

The header has no runtime control flow, but it shapes how the composite Aquantia driver is split. `aquantia_main.c` consumes most register definitions and private data, `aquantia_firmware.c` uses mailbox and reset definitions, `aquantia_hwmon.c` uses thermal definitions, and `aquantia_leds.c` uses LED register definitions.

## Dependencies

The header includes `<linux/device.h>` and `<linux/phy.h>`, and relies on kernel bitfield macros such as `BIT`, `GENMASK`, `FIELD_PREP`, and `GENMASK_ULL`. The hwmon probe declaration is conditionally compiled using `IS_REACHABLE(CONFIG_HWMON)`.

## Integration Points

It is the shared ABI between all files in the Aquantia subdirectory. The inline `aqr_hwmon_probe()` stub allows `aquantia_main.c` to call the probe unconditionally even when hwmon is not compiled.

## Risks

Because this file defines static arrays in a header, it should only be included by the Aquantia composite sources in ways that do not create unwanted duplicated data semantics. Register constants are heavily reused; a wrong field mask can affect firmware loading, LEDs, temperature readings, or link mode derivation.

## Test/Build Signals

Build signals include successful compilation of all Aquantia objects with and without `CONFIG_HWMON`. Runtime signals are coherent firmware fingerprints, SGMII statistic names matching `AQR107_SGMII_STAT_SZ`, and LED/hwmon helpers using the same register map as the main driver.
