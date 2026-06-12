# Research: sources/linux/drivers/media/tuners/tda827x.h

## Purpose
This public header defines the configuration and attach API for Philips TDA827X/TDA827XA tuner support.

## Important APIs/Data Structures
- `struct tda827x_config` provides optional board `init` and `sleep` callbacks, TDA8290-facing LNA configuration, an I2C switch address, and an AGC function pointer that the implementation may fill.
- `tda827x_attach()` attaches a tuner at a given I2C address and adapter to an existing DVB frontend.
- The disabled Kconfig inline stub logs and returns `NULL`.

## Control Flow
The header itself contains only the disabled-driver stub. In enabled builds, `tda827x_attach()` in `tda827x.c` allocates private state, installs initial tuner ops, and later probes the exact chip variant. The config fields are used for callbacks, LNA switching, and cross-driver AGC interaction.

## Dependencies
It includes Linux I2C, DVB frontend, and `tda8290.h` for the LNA enum. It is meant for media bridge or analog demod drivers that pair with these tuners.

## Integration Points
TDA8290 uses this header to attach TDA8275/TDA8275A tuners behind its I2C bridge. Board drivers may also call the attach API directly. The `agcf` callback pointer is a reverse integration point: the tuner implementation assigns an AGC freeze helper that TDA8290 can call.

## Risks
The config pointer is retained, so its lifetime must exceed tuner usage. Incorrect `switch_addr` or `config` values can break LNA control. Because `agcf` is writable by the tuner driver, callers should treat it as driver-owned after attach.

## Test/Build Signals
Build validation should cover enabled and disabled Kconfig paths. Runtime validation includes successful attach, version probe, board callbacks firing during init/sleep, and expected AGC callback assignment for old and A tuner variants.
