# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/i2c/Kbuild

## Purpose

This Kbuild fragment defines optional external I2C encoder modules used by the NV04 Nouveau display backend.

## Important APIs/Data Structures

- `ch7006-y := dispnv04/i2c/ch7006_drv.o dispnv04/i2c/ch7006_mode.o` defines the CH7006 module object list.
- `obj-$(CONFIG_DRM_NOUVEAU_CH7006) += ch7006.o` builds the CH7006 module when configured.
- `sil164-y := dispnv04/i2c/sil164_drv.o` defines the SIL164 module object list.
- `obj-$(CONFIG_DRM_NOUVEAU_SIL164) += sil164.o` builds the SIL164 module when configured.

## Control Flow

When included by `dispnv04/Kbuild`, this fragment evaluates Kconfig symbols and emits module targets for the selected I2C encoder drivers. These modules are separate from the main `nouveau.o` object list.

## Dependencies

The file depends on `CONFIG_DRM_NOUVEAU_CH7006` and `CONFIG_DRM_NOUVEAU_SIL164` from `Kconfig`. It also depends on the listed driver and mode source files existing under `dispnv04/i2c`.

## Integration Points

The generated `ch7006` and `sil164` modules integrate with Nouveau's `nouveau_i2c_encoder` infrastructure. `dfp.c` can initialize off-chip TMDS transmitters, and TV output paths can use the CH7006 encoder when detected through I2C.

## Risks

Because these are optional modules, hardware that needs an external encoder may lack output support if the module is disabled or unavailable. Missing `ch7006_mode.o` would compile the driver without its mode table and setup helpers.

## Test/Build Signals

Build signals are successful `ch7006.ko` and `sil164.ko` builds under the corresponding Kconfig options. Runtime signals include I2C driver registration, encoder probing, and Nouveau successfully attaching external encoder callbacks.
