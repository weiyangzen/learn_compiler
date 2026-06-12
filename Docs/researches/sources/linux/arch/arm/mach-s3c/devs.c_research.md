# Research: sources/linux/arch/arm/mach-s3c/devs.c

## Purpose
Defines the large set of static Samsung/S3C platform devices and helper functions that copy board-specific platform data into them.

## Important APIs/Data Structures
- Device-data helpers include `s3c_fb_set_platdata()`, `s3c_sdhci{0,1,2,3}_set_platdata()`, `s3c_i2c{0,1}_set_platdata()`, `samsung_keypad_set_platdata()`, `samsung_pwm_set_platdata()`, `dwc2_hsotg_set_platdata()`, and `s3c64xx_spi0_set_platdata()`.
- Static `platform_device` instances describe framebuffer, HSMMC, I2C, keypad, PWM, OHCI, HSOTG, and SPI devices.
- Resource tables and small platform-data defaults are embedded throughout the file.

## Control Flow
Machine code calls the `*_set_platdata()` helpers during boot, and each helper clones caller-supplied data into the matching static platform device. Later `s3c_arch_init()` or machine-specific setup registers the prepared devices with the platform bus.

## Dependencies
Depends on many Samsung platform-data headers, local GPIO and CPU headers, MMIO/IRQ constants, and the shared `s3c_set_platdata()` helper declared in `devs.h`.

## Integration Points
This file is the center of the legacy static-device model for S3C systems. It feeds almost every non-DT peripheral driver in the directory.

## Risks
Static platform devices and copied platform data are brittle interfaces. If a driver’s expected pdata layout changes, the breakage shows up here and often only at runtime.

## Test/Build Signals
The main signals are successful compilation under `CONFIG_SAMSUNG_ATAGS`, platform-device registration, and correct probe of the downstream peripheral drivers.
