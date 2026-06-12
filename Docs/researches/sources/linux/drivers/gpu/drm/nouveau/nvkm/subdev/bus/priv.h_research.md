# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bus/priv.h

## Purpose
Defines the private function-table contract for NVKM bus implementations and declares shared constructor/legacy NV50 routines.

## Important APIs/Data Structures
- This file has no C symbols; its API surface is the Kbuild object list consumed by the parent build.
- Local includes: `<subdev/bus.h>`.
- Data structures and declarations in this header define the local ABI used by sibling translation units.

## Control Flow
The header is declarative. Generation-specific files populate `struct nvkm_bus_func` with optional init, interrupt, and hardware sequencer callbacks, then call `nvkm_bus_new_()` from the common base.

## Dependencies
Depends on `subdev/bus.h` for `struct nvkm_bus` and the broader subdevice types. The optional HWSQ fields are consumed by `hwsq.c` and generation files that support sequencer upload.

## Integration Points
Included by all bus C files in this group. It is the local ABI between chipset constructors, the base subdevice wrapper, and the hardware sequencer helper.

## Risks
Callback fields are assumed non-null where the base layer invokes them, so generation definitions must provide matching functions. HWSQ size/execution values must match hardware limits or sequencer finalization fails at runtime.

## Test/Build Signals
Build catches struct-field mismatch. Runtime signals are successful bus init, interrupt dispatch, and HWSQ execution on NV50/G94-era hardware.
