# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/nouveau_i2c_encoder.c

## Purpose
This file provides the generic glue that binds an external I2C encoder chip driver to a nouveau DRM encoder. It creates the I2C client, loads the matching module, calls the chip-specific encoder initializer, and exposes thin wrappers suitable for DRM encoder helper callbacks.

## Important APIs/Data Structures
- `nouveau_i2c_encoder_init()` is the main binding routine. It consumes `struct i2c_board_info`, an adapter, and a `struct nouveau_i2c_encoder` wrapper.
- `nouveau_i2c_encoder_mode_fixup()`, `nouveau_i2c_encoder_detect()`, `nouveau_i2c_encoder_save()`, and `nouveau_i2c_encoder_restore()` delegate to chip-provided `encoder_i2c_funcs`.
- The code relies on `struct nouveau_i2c_encoder_driver` to retrieve `encoder_init()` from the matched Linux I2C driver.

## Control Flow
Initialization requests the I2C module by type name, creates the I2C client, verifies that a driver bound, pins the module with `try_module_get()`, stores the client in the encoder, and calls the chip driver's `encoder_init()`. If platform data is present, it is passed to `set_config()`. Error paths unwind module references and unregister the I2C client.

## Dependencies
It depends on Linux module and I2C client lifecycle APIs and the nouveau `encoder_i2c.h` abstraction. The wrapper functions assume the chip driver filled `encoder_i2c_funcs` during `encoder_init()`.

## Integration Points
NV04 TV and other external encoder paths call this to attach chips such as CH7006 or SIL164. The wrapper callbacks are installed in DRM helper function tables so the rest of modesetting can call ordinary encoder helpers while chip-specific logic remains isolated.

## Risks
If `i2c_new_client_device()` returns an error pointer, the subsequent driver check must remain compatible with kernel API expectations. The wrappers do not guard every optional callback except `mode_fixup`, so chip drivers must provide required callbacks such as `detect`, `save`, and `restore` when those wrappers are used.

## Test/Build Signals
Build coverage requires the nouveau I2C encoder abstractions to match the Linux I2C driver wrappers. Runtime signals include successful module autoload, clean failure with `-ENODEV` for absent chips, and correct delegation to chip callbacks during mode probing and suspend/resume.
