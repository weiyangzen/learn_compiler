# Research: sources/linux/drivers/gpu/drm/i915/gvt/firmware.c

## Purpose
`firmware.c` loads, validates, exposes, and frees the GVT golden hardware state firmware used to initialize virtual PCI config space and MMIO state. If a matching firmware blob is unavailable or invalid, it exposes the current captured state through sysfs so administrators can retrieve a golden state file.

## Important APIs and Data Structures
The exported functions are `intel_gvt_load_firmware()` and `intel_gvt_free_firmware()`. `struct gvt_firmware_header` defines the on-disk blob header: magic, CRC32, version, config-space size and offset, MMIO size and offset, followed by data. The sysfs interface uses `BIN_ATTR_SIMPLE_ADMIN_RO(gvt_firmware)`.

## Control Flow
`intel_gvt_load_firmware()` allocates firmware buffers, builds a device-specific path of the form `i915/gvt/vid_...golden_hw_state`, and calls `request_firmware()`. On success it verifies magic, version, CRC, sizes, vendor ID, device ID, and revision ID, then copies config-space and MMIO payloads into `gvt->firmware`. On request or verification failure it calls `expose_firmware_sysfs()`, which creates a firmware image from `i915->vgpu.initial_cfg_space` and `i915->vgpu.initial_mmio`, computes CRC, and publishes it as a binary sysfs file.

## Dependencies
This file depends on Linux firmware loading, CRC32, vmalloc, PCI IDs, and GVT/i915 state. It uses `gvt->device_info` sizes, `VGT_MAGIC`, `i915->vgpu.initial_cfg_space`, and `i915->vgpu.initial_mmio`.

## Integration Points
GVT device initialization calls `intel_gvt_load_firmware()` before vGPU creation paths consume `gvt->firmware.cfg_space` and `gvt->firmware.mmio`. Driver cleanup calls `intel_gvt_free_firmware()`, which also removes the sysfs binary file when firmware was not loaded from disk.

## Risks
The fallback path returns success after exposing sysfs even when no firmware was loaded, so callers must rely on `firmware_loaded` if they need to distinguish the modes. Firmware verification reads fields from blob offsets and assumes the blob is at least structurally large enough for the header and declared regions. Mismatched device IDs or MMIO/config sizes correctly reject a blob but require an administrator workflow to install a matching file.

## Test and Build Signals
Build signals include availability of firmware, CRC, PCI, and sysfs binary attribute APIs. Runtime validation includes successful firmware request and verification for known hardware, correct sysfs file creation when firmware is missing, CRC mismatch rejection, and leak-free cleanup of kmalloc/vmalloc and sysfs-private storage.
