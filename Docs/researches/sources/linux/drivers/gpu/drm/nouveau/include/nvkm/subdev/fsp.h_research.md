# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/fsp.h

## Purpose
This NVKM subdevice header declares the public interface for firmware security processor used to verify and boot GSP FMC images. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_fsp`, `nvkm_fsp_func`, `nvkm_subdev`, `nvkm_falcon`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_fsp_verify_gsp_fmc`, `nvkm_fsp_boot_gsp_fmc`, `gh100_fsp_new`, `gb100_fsp_new`, `gb202_fsp_new`.
- Macros/constants: `__NVKM_FSP_H__`.

## Control Flow
This header defines subdevice lifecycle and helper operations for firmware security processor used to verify and boot GSP FMC images. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<core/falcon.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need firmware security processor used to verify and boot GSP FMC images. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when firmware security processor used to verify and boot GSP FMC images may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `gh100_fsp_new`, `gb100_fsp_new`, `gb202_fsp_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
