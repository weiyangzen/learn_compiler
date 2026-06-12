# Research: sources/linux/drivers/accel/ethosu/Kconfig

## Purpose
- Declares the Kconfig option that enables the Arm Ethos-U65 or U85 DRM accelerator driver and its prerequisite subsystem selections.

## Important APIs/Data Structures
- Main symbol: `CONFIG_DRM_ACCEL_ARM_ETHOSU`.
- Dependencies: `HAS_IOMEM`, `DRM_ACCEL`, `ARM || ARM64 || COMPILE_TEST`.
- Selected subsystems: `DRM_GEM_DMA_HELPER`, `DRM_SCHED`, `GENERIC_ALLOCATOR`.

## Control Flow
- This file contributes build-time control flow only: when the symbol is enabled, Kbuild pulls in the Ethos-U sources and ensures the required helper subsystems are also enabled.

## Dependencies
- Consumed by Kconfig and later by the local `Makefile`.

## Integration Points
- Gates the entire Ethos-U driver stack including DMA-backed GEM handling and DRM scheduler support.

## Risks
- Missing or incorrect selects would fail later in compilation because the driver relies directly on DMA GEM helpers and DRM scheduler primitives.

## Test/Build Signals
- Build signals: the Ethos-U objects are compiled only when the symbol is enabled and its dependencies are satisfied.
- Runtime signals: none directly; this is configuration metadata.
