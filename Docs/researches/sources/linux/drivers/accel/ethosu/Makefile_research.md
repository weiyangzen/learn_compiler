# Research: sources/linux/drivers/accel/ethosu/Makefile

## Purpose
- Defines the Ethos-U driver build graph for Kbuild.

## Important APIs/Data Structures
- Top-level module target: `ethosu.o`.
- Object list: `ethosu_drv.o`, `ethosu_gem.o`, `ethosu_job.o`.

## Control Flow
- When `CONFIG_DRM_ACCEL_ARM_ETHOSU` is enabled, Kbuild links the three implementation files into the `ethosu` driver object.

## Dependencies
- Depends on the Kconfig symbol from the local `Kconfig`.

## Integration Points
- Connects the driver’s probe, memory-management, and scheduler logic into one module.

## Risks
- Omitting any object would leave a major subsystem of the driver missing at link time.

## Test/Build Signals
- Build signals: the expected object trio is linked into `ethosu.o`.
- Runtime signals: none directly; this is build metadata.
