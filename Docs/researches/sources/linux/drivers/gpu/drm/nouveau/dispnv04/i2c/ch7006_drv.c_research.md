# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_drv.c

## Purpose

This file implements the Chrontel CH7006 TV encoder I2C driver and its Nouveau I2C encoder callbacks. It handles encoder setup, TV mode validation/enumeration, detection of subconnector type, DRM TV properties, DPMS, save/restore, module parameters, and I2C driver registration.

## Important APIs/Data Structures

- `ch7006_encoder_funcs` supplies Nouveau I2C encoder operations for config, destroy, DPMS, save/restore, mode fixup/valid/set, detect, get modes, resource creation, and property updates.
- `ch7006_driver` wraps a Linux `i2c_driver` plus Nouveau `encoder_init`.
- `struct ch7006_priv` stores current params, selected mode/norm, TV property values, saved/current register state, chip version, and DPMS state.
- Module parameters are `debug`, `tv_norm`, and `scale`.
- `ch7006_probe()` reads the version ID and applies a required write to register `0x3d`.

## Control Flow

I2C module init registers the driver. Probe verifies the chip by reading `CH7006_VERSION_ID`. Nouveau encoder initialization allocates private state, assigns default PAL/norm/property values, reads module parameter overrides, and installs callback pointers. Mode fixup and validation accept only modes found by `ch7006_lookup_mode()`. Mode set fills the register shadow from the selected TV norm, input timing, sync flags, PLL/subcarrier/level/property helpers, power state, and then writes the complete state over I2C. Detection temporarily programs power/clock/detect registers, reads sense bits, sets the DRM TV subconnector property, and restores saved registers. Property changes update individual registers or trigger mode reprobe/reset when norm or scale changes.

## Dependencies

The file depends on Linux module and I2C APIs, DRM CRTC helper and TV property helpers, Nouveau I2C encoder glue, and CH7006 private helpers/data from `ch7006_priv.h` plus mode/setup routines from `ch7006_mode.c`.

## Integration Points

The module is built from `dispnv04/i2c/Kbuild` under `CONFIG_DRM_NOUVEAU_CH7006`. Nouveau display code reaches it through the generic I2C encoder abstraction and uses its callbacks during TV connector probing, mode setting, DPMS, and property changes.

## Risks

The chip accepts only a constrained mode table, so arbitrary DRM modes fail. Some property changes are rejected unless the connector is DPMS-off because they alter mode availability. Detection depends on sense bits and can classify SCART, S-Video, Composite, or Unknown. Register shadow state must stay synchronized with selective I2C writes.

## Test/Build Signals

Build signals include successful `ch7006.ko` creation with `ch7006_drv.o` and `ch7006_mode.o`. Runtime signals include version-ID detection, TV modes appearing for the selected norm/scale, property creation and updates, connector subconnector detection, DPMS power changes, and resume rewriting register `0x3d`.
