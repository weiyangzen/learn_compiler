# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1.h

## Purpose
This header defines the top-level VSP1 device model shared by all VSP1 implementation files. It records hardware feature flags, per-SoC capabilities, entity pointers, media/V4L2 state, and register access helpers.

## Important APIs/data structures
- `struct vsp1_device_info` describes version, model, generation, feature bitmap, entity counts, SoC discriminator, and whether the userspace API is enabled.
- `struct vsp1_device` holds MMIO, FCP/bus-master/reset resources, all entity pointers, entity/video lists, V4L2/media devices, media ops, DRM state, and VSPX state.
- Feature flags such as `VSP1_HAS_LUT`, `VSP1_HAS_BRU`, `VSP1_HAS_EXT_DL`, `VSP1_HAS_IIF`, and `VSP1_HAS_HSIT` gate entity creation and hardware setup.
- `vsp1_read()` and `vsp1_write()` are inline MMIO accessors.
- `vsp1_device_get()`, `vsp1_device_put()`, and `vsp1_reset_wpf()` are exported driver-level resource helpers.

## Control flow
The header has no executable flow beyond inline MMIO access. Runtime code fills `struct vsp1_device` during probe, assigns `info`, creates feature-gated entities, and uses `vsp1_feature()` to decide hardware and pipeline behavior.

## Dependencies
It depends on Linux I/O, lists, mutexes, media-device, V4L2 device/subdev, and `vsp1_regs.h` for register definitions. It forward-declares all entity-specific structures to avoid broad include coupling.

## Integration points
Every VSP1 source in this work item includes or relies on this header directly or indirectly. The DRM, display-list, entity, histogram, LIF/IIF, LUT/CLU, and BRx implementations all consume `struct vsp1_device` and `vsp1_feature()`.

## Risks
Feature flags and entity count limits must match hardware tables in `vsp1_drv.c`. Register accessors assume `mmio` is valid and runtime PM has made the hardware accessible. `bus_master` may point to an FCP device instead of `vsp1->dev`, so DMA allocation/mapping paths must use the correct field.

## Test/build signals
Build signals include all VSP1 objects compiling against this shared structure. Runtime signals include successful version lookup, feature-gated entity creation, register reads/writes after runtime resume, and correct media graph shape for each device variant.
