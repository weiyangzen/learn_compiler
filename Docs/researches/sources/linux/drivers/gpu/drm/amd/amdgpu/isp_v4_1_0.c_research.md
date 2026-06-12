# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/isp_v4_1_0.c

## Purpose

This file implements ISP v4.1.0 hardware setup for AMDGPU by creating MFD child devices for capture, I2C, and GPIO/pinctrl functions. It maps ISP register ranges and interrupt resources into child platform devices and exposes the implementation through `struct isp_funcs`.

## Important APIs/data structures

The exported API is `isp_v4_1_0_set_isp_funcs(struct amdgpu_isp *isp)`, which installs `isp_v4_1_0_funcs`. The callback table provides `.hw_init = isp_v4_1_0_hw_init` and `.hw_fini = isp_v4_1_0_hw_fini`.

Important data structures include `struct amdgpu_isp`, `struct amdgpu_device`, `struct mfd_cell`, `struct resource`, and `struct isp_platform_data`. The static `isp_4_1_0_int_srcid` array maps eight ISP ringbuffer write-pointer interrupt source IDs into Linux IRQ resources.

## Control flow

Hardware init validates that RMMIO space is present and large enough, allocates three MFD cells, allocates resource arrays and platform data, populates capture resources for the main ISP register range, PHY0 range, and eight IRQ mappings, then creates child cells named `amd_isp_capture`, `amd_isp_i2c_designware`, and `amdisp-pinctrl`. It calls `mfd_add_hotplug_devices` to register the children. On allocation or registration failure, it frees all allocated objects and returns the error.

Hardware fini removes child devices with `mfd_remove_devices` and frees all allocated resource, cell, and platform-data allocations.

## Dependencies

Dependencies include `amdgpu.h`, `isp_v4_1_0.h`, AMDGPU IRQ mapping, DRM error logging, Linux MFD device registration, resource descriptors, and the parent `amdgpu_isp` object. Register offsets and resource counts come from the matching header.

## Integration points

This file integrates the AMDGPU ISP block with separate Linux child drivers: capture, DesignWare I2C, and AMD ISP pinctrl/GPIO. It passes the AMDGPU device pointer, ASIC type, and base RMMIO size through `isp_platform_data`, and maps AMDGPU interrupt source IDs into IRQ resources for the capture child.

## Risks

The initial RMMIO size check compares against a small literal and must remain consistent with the maximum resource end offsets. Resource lifetime is manual; partial failure must free every allocation exactly once. `isp_v4_1_0_hw_fini` assumes init allocated the fields before freeing them. Incorrect interrupt source mappings or MMIO ranges would break child drivers while leaving the parent GPU driver loaded.

## Test/build signals

Build signals include compilation with MFD/resource APIs and ISP v4.1.0 interrupt headers. Runtime signals include successful `mfd_add_hotplug_devices`, visible child devices for capture/I2C/pinctrl, valid IRQ mappings for all eight ISP sources, clean hot-unplug/removal through `mfd_remove_devices`, and no allocation-leak or double-free reports on init failure paths.
