# Research: sources/linux/drivers/media/dvb-frontends/lgs8gxx.h

## Purpose
Defines the public configuration contract for the multi-product Legend Silicon LGS8GXX DTMB/DMB-TH frontend driver.

## Important APIs and Data Structures
Product ID macros identify supported demodulators. `struct lgs8gxx_config` carries product type, demod I2C address, serial/parallel TS settings, TS clock polarity/gating, IF clock and IF frequency, external ADC flags, ADC data format and edge/center controls, LGS8G75 ADC input range, and optional tuner address for the demod I2C gateway. `lgs8gxx_attach()` returns a DVB frontend.

## Control Flow
The header has only Kconfig-gated attach selection. When `CONFIG_DVB_LGS8GXX` is not reachable, the inline attach stub warns and returns `NULL`.

## Dependencies
Includes `<linux/dvb/frontend.h>` and `<linux/i2c.h>`. The config values are consumed directly by register programming in `lgs8gxx.c`.

## Integration Points
Bridge drivers use this header to instantiate a supported LGS product and describe board-specific IF, ADC, TS, and tuner-gate wiring.

## Risks
Most fields map directly to low-level register bits; invalid combinations are not validated in the header. Product IDs are numeric macros rather than a typed enum, so out-of-range values can compile.

## Test and Build Signals
Compile-time signal is successful inclusion and Kconfig selection. Runtime signal is a non-NULL frontend from `lgs8gxx_attach()` and lock behavior matching the configured product and IF/TS wiring.
