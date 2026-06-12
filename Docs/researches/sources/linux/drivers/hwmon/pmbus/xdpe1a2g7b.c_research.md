# Research: sources/linux/drivers/hwmon/pmbus/xdpe1a2g7b.c

## Purpose
This file supports Infineon XDPE1A2G5B and XDPE1A2G7B multiphase digital controllers through the PMBus hwmon core. It exposes a two-page device and detects whether VOUT uses linear format or NVIDIA PWM VID format.

## Important APIs/Data Structures
- `xdpe1a2g7b_info` provides static two-page PMBus capability flags and an `identify` callback.
- `xdpe1a2g7b_identify()` reads page 0 `PMBUS_VOUT_MODE`.
- `XDPE1A2G7B_NVIDIA_195MV` maps the supported VID code type to PMBus `nvidia195mv` VRM version for both pages.
- I2C and OF tables match `xdpe1a2g5b` and `xdpe1a2g7b`.

## Control Flow
Probe duplicates the PMBus template and calls `pmbus_do_probe()`. Identification reads `VOUT_MODE`; mode 0 selects linear VOUT and returns. Mode 1 selects VID VOUT, validates the NVIDIA 1.95 mV code type, and assigns the same `vrm_version` to both pages because configuration is shared between loops. Other modes or VID encodings fail identification.

## Dependencies
The driver depends on PMBus core VID support, I2C byte reads through PMBus helpers, and OF/I2C module matching.

## Integration Points
The PMBus core owns hwmon attribute creation and calls the identify callback before registering sensors. This file has no direct regulator, debugfs, or thermal integration.

## Risks
Only one NVIDIA VID encoding is accepted. The device pages are not fully independent, but the driver still exposes two pages; external users should not assume separate per-loop programming behavior. A bad or transient `VOUT_MODE` read aborts probe.

## Test/Build Signals
Build should validate PMBus namespace import. Runtime signals include successful detection of linear mode, successful NVIDIA VID mode with both pages using `nvidia195mv`, rejection of unknown VOUT modes, and expected page-specific hwmon attributes.
