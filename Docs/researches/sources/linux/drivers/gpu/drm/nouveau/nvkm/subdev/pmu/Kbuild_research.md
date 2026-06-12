# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/Kbuild

## Purpose
Lists PMU subdevice objects included in the nouveau `nvkm-y` build, covering common PMU support and generation-specific implementations.

## Important APIs/Data Structures
No C API is declared. The Kbuild object list includes `base.o`, `memx.o`, `gt215.o`, `gf100.o`, `gf119.o`, `gk104.o`, `gk110.o`, `gk208.o`, `gk20a.o`, `gm107.o`, `gm200.o`, `gm20b.o`, `gp102.o`, and `gp10b.o`.

## Control Flow
Kbuild appends each listed object to the nouveau build. Object order makes common support available before many generation files, though linking resolves symbols globally.

## Dependencies
Depends on the parent nouveau build system and on PMU generation files compiling for the selected kernel configuration.

## Integration Points
Integrates PMU firmware-loading, Falcon, MEMX, and generation-specific PMU implementations into the driver.

## Risks
Removing an object can break chipset constructor references. Adding objects here makes them part of the default nouveau build.

## Test/Build Signals
Primary signal is successful nouveau compilation/linking with all PMU object files present.
