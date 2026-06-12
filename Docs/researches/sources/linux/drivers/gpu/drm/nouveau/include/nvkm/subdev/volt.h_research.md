# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/volt.h

## Purpose
This NVKM subdevice header declares the public interface for voltage lookup, mapping, get, and set operations. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_volt`, `nvkm_volt_func`, `nvkm_subdev`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_volt_map`, `nvkm_volt_map_min`, `nvkm_volt_get`, `nvkm_volt_set_id`, `nv40_volt_new`, `gf100_volt_new`, `gf117_volt_new`, `gk104_volt_new`, `gk20a_volt_new`, `gm20b_volt_new`.
- Macros/constants: `__NVKM_VOLT_H__`.

## Control Flow
This header defines subdevice lifecycle and helper operations for voltage lookup, mapping, get, and set operations. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need voltage lookup, mapping, get, and set operations. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when voltage lookup, mapping, get, and set operations may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv40_volt_new`, `gf100_volt_new`, `gf117_volt_new`, `gk104_volt_new`, `gk20a_volt_new`, `gm20b_volt_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
