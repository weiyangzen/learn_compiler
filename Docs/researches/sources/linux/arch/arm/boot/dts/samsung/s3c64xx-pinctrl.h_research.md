# Research: sources/linux/arch/arm/boot/dts/samsung/s3c64xx-pinctrl.h

## Purpose
This header provides S3C64XX-specific DTS pinctrl constants for pull settings and mux function selection. It is the binding companion for the S3C64XX Samsung ARM board DTS files.

## Important APIs/Data Structures
It exports `S3C64XX_PIN_PULL_*` and `S3C64XX_PIN_FUNC_*` macros, including the external interrupt selector `S3C64XX_PIN_FUNC_EINT`. The structure is intentionally small because the older binding surface is simpler than Exynos.

## Control Flow
There is no executable logic. DTS nodes include these constants, and the Samsung pinctrl driver later consumes the compiled values.

## Dependencies
It depends on the S3C64XX pinctrl binding format and on DTS files using the right numeric domain for these older Samsung SoCs. It is separate from Exynos to avoid sharing incompatible encodings.

## Integration Points
The file is referenced by S3C64XX board device trees listed in the Samsung DTS makefile. It integrates with GPIO and alternate-function declarations for those systems.

## Risks
Because the constant space is small and numeric, misusing a macro from another Samsung family could still compile but configure the wrong behavior. The age of the platform also suggests lower test coverage.

## Test/Build Signals
The main build signal is that S3C64XX DTS files compile cleanly. Functional validation requires real hardware or board-level regression coverage for GPIO and interrupt routing.
