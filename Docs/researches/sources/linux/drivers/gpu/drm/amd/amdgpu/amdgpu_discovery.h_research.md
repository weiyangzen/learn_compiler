# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_discovery.h

## Purpose
`amdgpu_discovery.h` declares the public AMDGPU discovery interface and the persistent discovery state stored on `struct amdgpu_device`. It gives the rest of the driver access to discovery initialization/teardown, IP block selection, NPS information, and discovery dump support without exposing the parser internals.

## Important APIs and Data Structures
- `DISCOVERY_TMR_SIZE` and `DISCOVERY_TMR_OFFSET` define the default discovery table memory region size and location offset used by the implementation.
- `struct amdgpu_discovery_info` stores the debugfs blob wrapper, sysfs discovery root pointer, table offset and size, the allocated discovery binary buffer, and whether the TMR should be reserved.
- Forward declarations for `struct ip_discovery_top` and `struct drm_printer` keep this header lightweight.
- Public functions are `amdgpu_discovery_fini()`, `amdgpu_discovery_set_ip_blocks()`, `amdgpu_discovery_get_nps_info()`, and `amdgpu_discovery_dump()`.

## Control Flow
- Consumers call `amdgpu_discovery_set_ip_blocks()` during device setup. That implementation initializes `adev->discovery`, parses discovery data, and registers IP blocks.
- `amdgpu_discovery_fini()` tears down sysfs/debug state and frees the discovery binary.
- `amdgpu_discovery_get_nps_info()` can return cached discovery NPS data or refresh it directly from VRAM depending on the `refresh` argument.
- `amdgpu_discovery_dump()` emits the already-created sysfs-style discovery tree through a DRM printer.

## Dependencies
- Includes `<linux/debugfs.h>` for `struct debugfs_blob_wrapper`.
- Relies on AMDGPU core declarations for `struct amdgpu_device` and `struct amdgpu_gmc_memrange`, which are expected to be available to include users.
- The implementation depends on the discovery binary layout, but this header intentionally exposes only the stable wrapper and public calls.

## Integration Points
- `struct amdgpu_discovery_info` is embedded in `struct amdgpu_device` and is populated by `amdgpu_discovery.c`.
- Device initialization paths use `amdgpu_discovery_set_ip_blocks()` as a central hardware discovery and IP registration step.
- Memory partitioning code can use `amdgpu_discovery_get_nps_info()` to retrieve NPS type and memory ranges.
- Devcoredump or diagnostics code can call `amdgpu_discovery_dump()` to include parsed IP discovery state.

## Risks
- Header users depend on `struct amdgpu_device` having a valid `discovery` member initialized before NPS or dump calls.
- `DISCOVERY_TMR_SIZE` and `DISCOVERY_TMR_OFFSET` are defaults only; implementation can override them with firmware/PSP/ACPI/SR-IOV data.
- `ip_top` is an opaque pointer whose lifetime is controlled by discovery sysfs setup and teardown; consumers must not dereference it directly.

## Test and Build Signals
- Build succeeds when include ordering provides `struct amdgpu_device`, `struct amdgpu_gmc_memrange`, and DMA/debugfs types.
- Runtime success is visible through successful `amdgpu_discovery_set_ip_blocks()` probe and non-null discovery data when sysfs/debug dump paths are enabled.
- NPS callers should check return values for `-EINVAL`, `-ENOENT`, and `-ENOSPC`, which indicate missing data, bad buffers, or insufficient range storage.
