# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/timer.h

## Purpose
This NVKM subdevice header declares the public interface for PTIMER time reads, alarm scheduling, and wait helpers. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_alarm`, `list_head`, `nvkm_timer`, `nvkm_timer_func`, `nvkm_subdev`, `nvkm_timer_wait`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_alarm_init`, `nvkm_timer_read`, `nvkm_timer_alarm`, `nvkm_timer_wait_init`, `nvkm_timer_wait_test`, `nv04_timer_new`, `nv40_timer_new`, `nv41_timer_new`, `gk20a_timer_new`.
- Macros/constants: `__NVKM_TIMER_H__`, `NVKM_DELAY`, `nvkm_nsec`, `nvkm_usec`, `nvkm_msec`, `nvkm_wait_nsec`, `nvkm_wait_usec`, `nvkm_wait_msec`.

## Control Flow
This header defines subdevice lifecycle and helper operations for PTIMER time reads, alarm scheduling, and wait helpers. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need PTIMER time reads, alarm scheduling, and wait helpers. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when PTIMER time reads, alarm scheduling, and wait helpers may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_timer_new`, `nv40_timer_new`, `nv41_timer_new`, `gk20a_timer_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
