# Research: sources/linux/arch/arm/mach-s3c/dev-audio-s3c64xx.c

## Purpose
Defines S3C64XX I2S platform devices and the GPIO-mux callback that configures the relevant audio pins.

## Important APIs/Data Structures
- `s3c64xx_i2s_cfg_gpio()` switches GPIO banks/functions based on controller ID.
- `s3c64xx_device_iis0` and `s3c64xx_device_iis1` are exported `platform_device` definitions with `s3c_audio_pdata`.
- Resource tables describe the MMIO ranges for IIS0 and IIS1.

## Control Flow
Audio machine code registers one of the exported platform devices, and the I2S driver later calls `cfg_gpio` during probe. The callback selects the correct GPIO base or special-case pin configuration for the requested controller and muxes the pins to their I2S alternate functions.

## Dependencies
Depends on local GPIO numbering/macros, `s3c_gpio_cfgpin*()` from the Samsung GPIO layer, S3C memory-map constants, and the ASoC S3C platform-data type.

## Integration Points
Provides static platform devices consumed by the Samsung I2S driver and referenced through `devs.h`.

## Risks
GPIO muxing is controller-ID dependent and partially hard-coded. Wrong alternate-function values or pin ranges would break audio silently.

## Test/Build Signals
Successful export/linkage of the platform devices and working I2S pinmux on S3C64XX boards are the relevant signals.
