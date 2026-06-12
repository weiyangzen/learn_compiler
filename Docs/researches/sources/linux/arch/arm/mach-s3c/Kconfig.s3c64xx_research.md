# Research: sources/linux/arch/arm/mach-s3c/Kconfig.s3c64xx

## Purpose
Defines the deprecated S3C64XX machine-family configuration, per-CPU options, optional setup helpers, and machine targets such as Cragganmore and DT boot.

## Important APIs/Data Structures
- Top-level symbol is `ARCH_S3C64XX`.
- CPU and helper symbols include `CPU_S3C6400`, `CPU_S3C6410`, `S3C64XX_PL080`, and the various `S3C64XX_SETUP_*` toggles.
- Machine targets include `MACH_WLF_CRAGG_6410` and `MACH_S3C64XX_DT`.

## Control Flow
Declarative only. Enabling `ARCH_S3C64XX` pulls in the common Samsung layer and device support. Selecting one of the machine options then brings in the relevant setup helpers and platform devices through the Makefiles.

## Dependencies
Depends on `ARCH_MULTI_V6`, and in some branches on `ATAGS`, `I2C=y`, and `PM`. It selects many shared Samsung subsystems and advertises the platform’s deprecation status.

## Integration Points
This file is the configuration switchboard for the S3C source files in this subset, especially `Makefile.s3c64xx`, `cpu.c`, `cpuidle-s3c64xx.c`, and the device-definition files.

## Risks
The explicit deprecation warning matters: stale configs or removed upstream support can strand these machine files. The mixed ATAGS/DT paths also make build coverage dependent on unusual config combinations.

## Test/Build Signals
Signals include the expected menu entries, deprecation messaging, and correct object selection for Cragganmore vs DT machine builds.
