# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_platform.h

## Purpose
`nouveau_platform.h` declares the platform-driver entry used for Tegra/SOC Nouveau devices.

## Important APIs/Data Structures
It exports `extern struct platform_driver nouveau_platform_driver` and includes `nouveau_drv.h` for the shared driver declarations needed by the implementation.

## Control Flow
The header contains no executable flow. Platform registration code references the exported driver object.

## Dependencies
It depends on Linux platform driver types through the including context and on Nouveau private driver state.

## Integration Points
`nouveau_platform.c` defines the driver, probe/remove hooks, OF match table, and PM hooks.

## Risks
Because this is only a declaration boundary, risks are mainly configuration-related: platform support must only be registered when the implementation and OF data are built.

## Test/Build Signals
Build success requires the definition in `nouveau_platform.c`. Runtime signal is platform bus probing matching NVIDIA Tegra GPU compatible strings.
