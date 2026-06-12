# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/devinit.h

## Purpose
This NVKM subdevice header declares the public interface for device initialization, PLL programming, memory init, and POST. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_devinit`, `nvkm_devinit_func`, `nvkm_subdev`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_devinit_mmio`, `nvkm_devinit_pll_set`, `nvkm_devinit_meminit`, `nvkm_devinit_post`, `nv04_devinit_new`, `nv05_devinit_new`, `nv10_devinit_new`, `nv1a_devinit_new`, `nv20_devinit_new`, `nv50_devinit_new`, `g84_devinit_new`, `g98_devinit_new`, `gt215_devinit_new`, `mcp89_devinit_new`, `gf100_devinit_new`, `gm107_devinit_new`, `gm200_devinit_new`, `gv100_devinit_new`, `tu102_devinit_new`, `ga100_devinit_new`.
- Macros/constants: `__NVKM_DEVINIT_H__`.

## Control Flow
This header defines subdevice lifecycle and helper operations for device initialization, PLL programming, memory init, and POST. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need device initialization, PLL programming, memory init, and POST. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when device initialization, PLL programming, memory init, and POST may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_devinit_new`, `nv05_devinit_new`, `nv10_devinit_new`, `nv1a_devinit_new`, `nv20_devinit_new`, `nv50_devinit_new`, `g84_devinit_new`, `g98_devinit_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
