# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/Kbuild

## Purpose
This Kbuild fragment includes the Nouveau display engine core, helper objects, generation backends, and user-facing display object files in the NVKM build.

## Important APIs/Data Structures
- Core/helper objects include `base.o`, `chan.o`, `conn.o`, `dp.o`, `hdmi.o`, `head.o`, `ior.o`, `outp.o`, and `vga.o`.
- Generation backends include `nv04.o` through `ga102.o`.
- User-facing objects include `udisp.o`, `uconn.o`, `uoutp.o`, and `uhead.o`.

## Control Flow
There is no runtime control flow. The fragment determines which display files are compiled and linked into the driver.

## Dependencies
It depends on the surrounding NVKM Kbuild system and on every listed source file existing at the matching path.

## Integration Points
Device chip tables in `device/base.c` reference display constructors supplied by these objects. User-device class enumeration can expose display classes only when the display engine objects are linked and instantiated.

## Risks
Display support is split across shared helpers, generation files, and user APIs. Omitting a helper can break many generations; omitting a generation file can break chip-table links or remove support for that display engine.

## Test/Build Signals
Kernel build output should compile all listed display objects. Link errors involving generation display constructors or user display classes point to missing Kbuild entries or stale declarations.
