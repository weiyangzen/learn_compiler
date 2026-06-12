# Research: sources/linux/drivers/gpib/agilent_82357a/Makefile

## Purpose
- Builds the Agilent/Keysight 82357A/B USB GPIB adapter driver when enabled.
- Maps `CONFIG_GPIB_AGILENT_82357A` to the `agilent_82357a.o` object.

## Important APIs/Data Structures
- Uses `obj-$(CONFIG_GPIB_AGILENT_82357A) += agilent_82357a.o`.
- Defines no runtime structures or callbacks itself.

## Control Flow
- kbuild includes the source only when the USB dongle driver is configured.
- Runtime USB and GPIB registration is in the C source.

## Dependencies
- Depends on Kconfig selecting USB and GPIB common support.
- Uses parent GPIB include flags for shared headers.

## Integration Points
- Connects the 82357A/B USB adapter implementation to the GPIB build.
- Expected module output is `agilent_82357a`.

## Risks
- Object-list drift would omit the driver from builds.
- Missing USB/GPIB dependencies surface as compile or link errors.

## Test/Build Signals
- `CONFIG_GPIB_AGILENT_82357A=m` should build `agilent_82357a.ko`.
- USB/GPIB helper link failures indicate dependency drift.
