# Research: sources/linux/arch/arm/mach-s3c/fb.h

## Purpose
Declares the legacy S3C framebuffer platform-data setup helpers.

## Important APIs/Data Structures
- Re-exports `struct s3c_fb_platdata`.
- Declares `s3c_fb_set_platdata()` for copying machine framebuffer data into the static device.
- Declares `s3c64xx_fb_gpio_setup_24bpp()` for configuring 24bpp LCD pinmux on S3C64XX.

## Control Flow
No runtime logic is present. Machine code calls the declared helpers during boot.

## Dependencies
Depends on `linux/platform_data/video_s3c.h`.

## Integration Points
Used by board files and `devs.c` to connect display hardware descriptions to the framebuffer driver.

## Risks
As a legacy pdata interface, it is sensitive to driver contract changes and to the accuracy of the GPIO-setup routine implemented elsewhere.

## Test/Build Signals
Compile-time coverage plus successful framebuffer probe and pinmux setup on S3C64XX boards are the relevant signals.
