# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/bus.h

## Purpose
This NVKM subdevice header declares the public interface for bus subdevice and hardware sequencer operations. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_bus`, `nvkm_bus_func`, `nvkm_subdev`, `nvkm_hwsq`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_hwsq_init`, `nvkm_hwsq_fini`, `nvkm_hwsq_wr32`, `nvkm_hwsq_setf`, `nvkm_hwsq_wait`, `nvkm_hwsq_wait_vblank`, `nvkm_hwsq_nsec`, `nv04_bus_new`, `nv31_bus_new`, `nv50_bus_new`, `g94_bus_new`, `gf100_bus_new`.
- Macros/constants: `__NVKM_BUS_H__`.

## Control Flow
This header defines subdevice lifecycle and helper operations for bus subdevice and hardware sequencer operations. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need bus subdevice and hardware sequencer operations. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when bus subdevice and hardware sequencer operations may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_bus_new`, `nv31_bus_new`, `nv50_bus_new`, `g94_bus_new`, `gf100_bus_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
