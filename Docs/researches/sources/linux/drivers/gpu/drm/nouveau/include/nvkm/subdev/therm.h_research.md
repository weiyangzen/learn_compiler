# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/therm.h

## Purpose
This NVKM subdevice header declares the public interface for thermal sensor, fan, threshold, and clock-gating control. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_therm_clkgate_init`, `nvkm_therm_clkgate_pack`, `nvkm_therm`, `nvkm_therm_func`, `nvkm_subdev`, `nvkm_alarm`, `nvbios_therm_trip_point`, `nvbios_therm_sensor`, `nvkm_fan`, `i2c_client`, `nvkm_device`.
- Enums: `nvkm_therm_thrs_direction`, `nvkm_therm_thrs_state`, `nvkm_therm_thrs`, `nvkm_therm_fan_mode`, `nvkm_therm_attr_type`, `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_therm_temp_get`, `nvkm_therm_fan_sense`, `nvkm_therm_cstate`, `nvkm_therm_clkgate_init`, `nvkm_therm_clkgate_enable`, `nvkm_therm_clkgate_fini`, `nv40_therm_new`, `nv50_therm_new`, `g84_therm_new`, `gt215_therm_new`, `gf119_therm_new`, `gk104_therm_new`, `gm107_therm_new`, `gm200_therm_new`, `gp100_therm_new`.
- Macros/constants: `__NVKM_THERM_H__`.

## Control Flow
This header defines subdevice lifecycle and helper operations for thermal sensor, fan, threshold, and clock-gating control. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<subdev/bios.h>`, `<subdev/bios/therm.h>`, `<subdev/timer.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership; NVKM BIOS byte readers and versioned VBIOS table layouts.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need thermal sensor, fan, threshold, and clock-gating control. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when thermal sensor, fan, threshold, and clock-gating control may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv40_therm_new`, `nv50_therm_new`, `g84_therm_new`, `gt215_therm_new`, `gf119_therm_new`, `gk104_therm_new`, `gm107_therm_new`, `gm200_therm_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
