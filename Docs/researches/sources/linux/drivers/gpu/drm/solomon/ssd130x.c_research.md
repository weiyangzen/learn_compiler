# Research: sources/linux/drivers/gpu/drm/solomon/ssd130x.c

## Purpose
Implements the shared DRM/KMS core for Solomon SSD130x, SSD132x, SSD133x, and compatible SH110x OLED controllers across I2C/SPI transports.

## Important APIs/data structures
Exports `ssd130x_variants`, `ssd130x_probe()`, `ssd130x_remove()`, and `ssd130x_shutdown()`. Key structures are `ssd130x_device`, `ssd130x_deviceinfo`, `ssd130x_plane_state`, and `ssd130x_crtc_state`.

## Control flow
Probe allocates a DRM device, obtains variant info, parses firmware properties, gets reset/regulator resources, registers a backlight, initializes family-specific plane/CRTC/encoder helpers, registers DRM, and starts client setup. Encoder enable powers the panel, runs family-specific init, turns the display on, and enables backlight. Atomic updates convert XRGB8888 damage into monochrome page bytes, 4-bit grayscale segment bytes, or RGB332 color bytes depending on family.

## Dependencies
Uses regmap, GPIO, regulator, PWM, backlight, DRM shmem GEM, shadow plane helpers, damage helpers, format conversion, and fixed-mode connector helpers.

## Integration points
I2C and SPI shims supply regmap and variant match data. Family helper tables select init, atomic check/update/disable, and encoder behavior.

## Risks
Several update helpers ignore returned errors from lower write paths. Custom atomic buffers are allocated during check and must match family dimensions. Firmware properties strongly affect timing, offsets, charge pump, and addressing mode.

## Test/build signals
Builds under `CONFIG_DRM_SSD130X`. Runtime signals include successful regulator/backlight registration, DRM registration, display-on command, and correct updates across SSD130x/132x/133x formats.
