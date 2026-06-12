# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/Kbuild

## Purpose
Lists the MXM subdevice objects that are always included in the nouveau `nvkm-y` build.

## Important APIs/Data Structures
No C APIs are declared here. The data structure is the Kbuild `nvkm-y` object list: `base.o`, `mxms.o`, and `nv50.o`.

## Control Flow
Kbuild consumes these lines during kernel object aggregation. The ordering ensures core MXM support, MXMS parsing, and NV50-era DCB sanitization are all compiled.

## Dependencies
Depends on the parent nouveau Kbuild including this directory. The listed objects depend on BIOS, I2C, ACPI/WMI, and DCB helpers in their C files.

## Integration Points
Integrates the MXM subdevice implementation into the broader `nvkm` built-in object set.

## Risks
Removing an object breaks either MXM data discovery, MXMS parsing, or NV50 DCB fixups. Adding optional objects here would make them unconditional unless guarded elsewhere.

## Test/Build Signals
The primary signal is successful kernel/nouveau compilation with all three MXM object files present in the link.
