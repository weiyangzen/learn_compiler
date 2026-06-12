# Research: sources/linux/sound/soc/codecs/ntpfw.h

## Purpose
This header declares the shared firmware-loading API for Neofidelity amplifier drivers.

## Important APIs/Data Structures
The only public function is `ntpfw_load(struct i2c_client *i2c, const char *name, const u32 magic)`, which loads a named firmware image, validates the expected magic value, and writes the image to the amplifier through the supplied I2C client. No public firmware structures are exposed.

## Control Flow
The header has no executable logic. It documents the expected inputs and return contract for `ntpfw_load()`: return 0 on success or a negative error code on failure.

## Dependencies
The declaration depends on `struct i2c_client` from `<linux/i2c.h>` and firmware types from `<linux/firmware.h>`. Include guards prevent duplicate declarations.

## Integration Points
NTP amplifier drivers include this header and call `ntpfw_load()` during component probe and resume. The caller supplies model-specific firmware filename and magic constants.

## Risks
The header intentionally hides the firmware container layout, so all callers rely on `ntpfw.c` for validation. The prototype uses `const u32 magic` while the implementation accepts `u32 magic`; this is ABI-compatible in C but worth keeping aligned for clarity.

## Test/Build Signals
Successful compilation of `ntp8835.c`, `ntp8918.c`, and `ntpfw.c` validates this header. Linkage depends on the implementation exporting `ntpfw_load()`.
