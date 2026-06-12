# Research: sources/linux/arch/arm/mach-s3c/Makefile.s3c64xx

## Purpose
Adds S3C64XX-specific power-management, core, DMA, device, setup-helper, and machine objects to the broader Samsung machine build.

## Important APIs/Data Structures
- PM-related objects: `pm-s3c64xx.o`, `sleep-s3c64xx.o`, `cpuidle-s3c64xx.o`, and `irq-pm-s3c64xx.o`.
- Core objects: `s3c64xx.o`, optional `s3c6410.o`, and optional `pl080.o`.
- Device and setup helpers: `dev-uart-s3c64xx.o`, `dev-audio-s3c64xx.o`, and various `setup-*` files.
- Machine objects: `mach-crag6410*.o` and `mach-s3c64xx-dt.o`.

## Control Flow
No runtime logic is present. The file partitions the S3C64XX implementation by PM capability, ATAGS legacy support, setup helper, and machine selection.

## Dependencies
Depends on the `ARCH_S3C64XX` Kconfig family and multiple subordinate config symbols.

## Integration Points
It is the immediate build hook for most S3C64XX-specific files in this work item, especially `cpuidle-s3c64xx.c`, `dev-audio-s3c64xx.c`, and `dev-uart-s3c64xx.c`.

## Risks
Conditional build coverage is broad; debugging a missing symbol often requires checking this file first.

## Test/Build Signals
The expected objects should appear only under their corresponding config combinations.
