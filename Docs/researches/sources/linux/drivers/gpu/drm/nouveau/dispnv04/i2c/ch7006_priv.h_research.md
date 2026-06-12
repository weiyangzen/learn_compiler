# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_priv.h

## Purpose
This private header defines the CH7006 encoder driver's shared state, fixed-point helpers, public internal function prototypes, debug macros, and register/bitfield constants. It is the contract between the CH7006 mode-programming code and the chip driver.

## Important APIs/Data Structures
- `enum ch7006_tv_norm`, `struct ch7006_tv_norm_info`, and `struct ch7006_mode` describe supported TV standards and driver modes.
- `struct ch7006_state` stores the 0x26-byte register image; `struct ch7006_priv` stores user properties, current mode/norm, saved state, chip version, and last DPMS state.
- `to_ch7006_priv()` bridges a DRM encoder to private I2C encoder state.
- `bitf`, `bitfs`, `setbitf`, `unbitf`, `interpolate()`, and `round_fixed()` provide compact register-field and fixed-point operations.

## Control Flow
The header does not execute control flow by itself, but it shapes all CH7006 control paths. The driver fills `struct ch7006_priv`, setup routines mutate `priv->state.regs`, and save/load helpers transfer that image through the I2C client. Register field macros are used throughout setup to encode multi-bit values into CH7006 registers.

## Dependencies
It includes DRM probe helper declarations plus nouveau's I2C encoder and public CH7006 parameter headers. The register constants are consumed by `ch7006_mode.c` and the CH7006 chip driver.

## Integration Points
The private struct stores connector properties such as scale, margins, brightness, contrast, flicker, and subconnector selection. External module parameters and exported norm/mode arrays declared here are shared with the driver file that registers the I2C device.

## Risks
The bitfield macro style relies on unusual macro arguments such as `8, 2:1`; misuse can produce compile-time or silent encoding errors. The fixed-point constants mix integer and floating literal initialization in tables, so care is needed around precision and compiler warnings. Register image size and register constants must remain aligned with CH7006 hardware expectations.

## Test/Build Signals
A clean build of CH7006 files validates the macro encodings and prototypes. Runtime confidence comes from property changes landing in the intended register fields and suspend/resume preserving the chip state via `struct ch7006_state`.
