# Research: sources/linux/drivers/gpu/drm/radeon/radeon_kms.c

## Purpose
This file is the KMS-facing driver glue for Radeon. It handles device load/unload, userspace info ioctls, per-file VM setup/teardown, HyperZ/CMASK ownership, and DRM vblank callbacks.

## Important APIs/data structures
- `radeon_driver_load_kms()` and `radeon_driver_unload_kms()` are the main KMS lifecycle entry points.
- `radeon_info_ioctl()` services `DRM_RADEON_INFO` queries for device ids, tiling, rings, clocks, memory usage, VM limits, firmware versions, and allowed register reads.
- `radeon_driver_open_kms()` and `radeon_driver_postclose_kms()` manage per-file `struct radeon_fpriv` and `struct radeon_vm`.
- `radeon_set_filp_rights()` grants/revokes single-owner HyperZ and CMASK access.
- `radeon_get_vblank_counter_kms()`, `radeon_enable_vblank_kms()`, and `radeon_disable_vblank_kms()` implement vblank hooks.

## Control flow
Load determines bus type, initializes AGP write-combining if present, marks PX runtime-PM capability when appropriate, calls non-display device init, then modeset init and optional ACPI init. Unload reverses runtime-PM, ACPI, modeset, device, and AGP resources. The info ioctl switches on request ids, sometimes copies an input value from userspace, populates 32-bit or 64-bit output, validates family support, and copies back. Open creates a VM for Cayman+ files, maps the IB pool read-only at `RADEON_VA_IB_OFFSET`, and drops runtime-PM usage. Postclose clears ownership, frees UVD/VCE handles, removes the IB pool VA, and finalizes the VM.

## Dependencies
The file depends on DRM ioctl/file structures, PCI, AGP, runtime PM, VGA switcheroo/PX detection, Radeon device/modeset/VM/BO/UVD/VCE/PM helpers, TTM resource managers, and uaccess helpers. It includes `radeon_kms.h` for vblank prototypes.

## Integration points
This is a central bridge between the DRM core and Radeon internals. Userspace DDX/Mesa query capabilities through `radeon_info_ioctl()`. IB submission depends on per-file VM setup from open. IRQ code uses the vblank callbacks declared in `radeon_kms.h`. Modeset and device init/fini are sequenced here.

## Risks
The info ioctl is ABI-facing; request semantics and family gates must remain stable. Copy-from/to-user sizes vary for 32-bit and 64-bit outputs. Runtime PM get/put balance is important on open/close and PX load/unload paths. VM error unwind must remove partially created mappings without leaking the file private object.

## Test/build signals
Build signals include successful linkage of DRM driver callbacks and all `RADEON_INFO_*` constants. Runtime signals include successful KMS load, `DRM_RADEON_INFO` queries from userspace, correct runtime-PM autosuspend on PX systems, per-process VM creation on Cayman+, and stable vblank counters during page flipping.
