# Research: sources/linux/drivers/gpu/drm/nouveau/include/dispnv04/i2c/encoder_i2c.h

## Purpose
- Defines Nouveau's common wrapper contract for display encoders controlled over I2C.
- Splits GPU-facing DRM encoder handling from chip-specific I2C driver callbacks.

## Important APIs/Data Structures
- `struct nouveau_i2c_encoder_funcs` lists optional callbacks for configuration, destroy, DPMS, save/restore, mode validation/fixup/set, detect, mode enumeration, resource creation, and property setting.
- `struct nouveau_i2c_encoder` embeds `struct drm_encoder`, callback/private pointers, and the backing `struct i2c_client`.
- `struct nouveau_i2c_encoder_driver` wraps `struct i2c_driver` and provides `encoder_init()`.
- Helpers include `to_encoder_i2c()`, `get_encoder_i2c_funcs()`, `nouveau_i2c_encoder_get_client()`, `nouveau_i2c_encoder_destroy()`, and wrapper prototypes for mode/detect/save/restore.

## Control Flow
- `nouveau_i2c_encoder_init()` is the creation path that binds a DRM encoder to an I2C adapter/client and chip driver.
- Runtime display code calls wrapper helpers, which dispatch through `encoder_i2c_funcs` when a chip-specific callback exists.
- Destroy unregisters the I2C client, clears the encoder's client pointer, and drops the owning module reference.

## Dependencies
- Depends on Linux I2C, DRM CRTC/encoder types, container macros, module reference handling, and chip-specific encoder drivers.
- Provides the type contract used by CH7006, SIL164, and other external encoder implementations.

## Integration Points
- Bridges DRM encoder helper callbacks, connector-like operations, I2C device lifetime, and Nouveau board-specific setup.
- Lets GPU code select and wrap an active external encoder without making the common DRM layer call chip-private callbacks directly.

## Risks
- Lifetime is subtle because `nouveau_i2c_encoder_destroy()` unregisters the I2C device and manipulates module references.
- Optional callbacks require wrappers to handle missing function pointers consistently.
- The embedded `drm_encoder` means container conversions must only be used on properly initialized objects.

## Test/Build Signals
- Build success validates callback signatures against current DRM and I2C APIs.
- Runtime signals include successful I2C client creation/destruction, mode validation, detection, save/restore, and property propagation for external encoders.
