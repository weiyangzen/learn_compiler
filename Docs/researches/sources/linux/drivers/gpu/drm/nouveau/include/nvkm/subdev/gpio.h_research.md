# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/gpio.h

## Purpose
This NVKM subdevice header declares the public interface for GPIO lookup, get/set, reset, and notification events. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_gpio_ntfy_req`, `nvkm_gpio_ntfy_rep`, `nvkm_gpio`, `nvkm_gpio_func`, `nvkm_subdev`, `nvkm_event`, `dcb_gpio_func`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_gpio_reset`, `nvkm_gpio_find`, `nvkm_gpio_set`, `nvkm_gpio_get`, `nv10_gpio_new`, `nv50_gpio_new`, `g94_gpio_new`, `gf119_gpio_new`, `gk104_gpio_new`, `ga102_gpio_new`.
- Macros/constants: `__NVKM_GPIO_H__`, `NVKM_GPIO_HI`, `NVKM_GPIO_LO`, `NVKM_GPIO_TOGGLED`.

## Control Flow
This header defines subdevice lifecycle and helper operations for GPIO lookup, get/set, reset, and notification events. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<core/event.h>`, `<subdev/bios.h>`, `<subdev/bios/gpio.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership; NVKM BIOS byte readers and versioned VBIOS table layouts.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need GPIO lookup, get/set, reset, and notification events. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when GPIO lookup, get/set, reset, and notification events may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv10_gpio_new`, `nv50_gpio_new`, `g94_gpio_new`, `gf119_gpio_new`, `gk104_gpio_new`, `ga102_gpio_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
