# Research: sources/linux/arch/arm/mach-s3c/Kconfig

## Purpose
Defines the shared Samsung/S3C platform configuration layer and common legacy ATAGS-based device-selection symbols.

## Important APIs/Data Structures
- Core symbols include `PLAT_SAMSUNG`, `SAMSUNG_PM`, `SAMSUNG_ATAGS`, `GPIO_SAMSUNG`, `SAMSUNG_PM_GPIO`, and `SAMSUNG_WAKEMASK`.
- It also defines many device toggles such as `S3C_DEV_HSMMC*`, `S3C_DEV_I2C1`, `S3C_DEV_FB`, `S3C_DEV_USB_*`, `S3C64XX_DEV_SPI0`, `SAMSUNG_DEV_KEYPAD`, and `SAMSUNG_DEV_PWM`.
- Sources `arch/arm/mach-s3c/Kconfig.s3c64xx`.

## Control Flow
This is declarative Kconfig glue. Choosing the Samsung platform layer and optional ATAGS support controls whether static platform devices, UART setup, GPIO legacy code, and PM helper files are compiled.

## Dependencies
Depends heavily on `ARCH_S3C64XX`, `ATAGS`, and `PM`, and selects generic Samsung support infrastructure.

## Integration Points
It is the config root for the `mach-s3c` file set in this work item and directly influences both `Makefile` object selection and runtime style (legacy ATAGS/static devices vs DT-only boot).

## Risks
The split between legacy ATAGS and newer DT boot is easy to misconfigure. Many source files in this directory are only meaningful when `SAMSUNG_ATAGS` remains enabled.

## Test/Build Signals
Good signals are correct Kconfig visibility of the Samsung options and expected object inclusion/exclusion when `SAMSUNG_ATAGS`, `GPIO_SAMSUNG`, and PM symbols change.
