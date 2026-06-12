# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/tvnv04.c

## Purpose
This file implements NV04 external TV encoder support for boards using an I2C CH7006 encoder. It identifies the encoder on an I2C bus, creates a DRM TVDAC encoder, manages CRTC/RAMDAC TV binding, and delegates chip-specific operations to the generic nouveau I2C encoder callbacks.

## Important APIs/Data Structures
- `nv04_tv_encoder_info[]` describes the CH7006 I2C address and platform parameters.
- `nv04_tv_identify()` probes the requested I2C bus for a supported TV encoder.
- `nv04_tv_dpms()`, `nv04_tv_prepare()`, `nv04_tv_mode_set()`, and `nv04_tv_commit()` implement DRM helper behavior around legacy TV routing.
- `nv04_tv_create()` allocates and registers the DRM encoder and binds the I2C encoder client.

## Control Flow
Creation first probes the I2C bus for CH7006, allocates `struct nouveau_encoder`, initializes DRM encoder helpers, assigns save/restore to I2C wrappers, then calls `nouveau_i2c_encoder_init()`. During prepare, the target head is unbound from flat-panel output, peer-head TV binding is cleared on dual-head cards, and TV output is bound to the selected head. Mode set stores TV timing delays in the mode register cache and calls the CH7006 mode-set callback. DPMS updates PLL selection and then delegates to the external encoder.

## Dependencies
The file depends on nouveau DRM, register, encoder, connector, CRTC, and HW helpers, plus the public CH7006 platform data definitions. It uses NV04 RAMDAC/CRTC register constants from the legacy register map.

## Integration Points
This is the bridge between nouveau's DCB output entry and the external CH7006 chip driver. It attaches the created encoder to a DRM connector and shares save/restore through the common nouveau encoder hooks.

## Risks
The path assumes the I2C bus from the DCB entry is valid after successful identify. TV PLL selection and VGA CRTC bit manipulation are head-sensitive and can disturb other outputs if binding logic is wrong. External encoder failures after DRM encoder initialization must unwind cleanly.

## Test/Build Signals
Runtime signals include successful CH7006 probe on the DCB I2C bus, correct connector mode/resource creation, TV output binding to the requested CRTC, and clean DPMS transitions without disrupting the other head. Build coverage requires the CH7006 I2C module interfaces to match the generic wrapper.
