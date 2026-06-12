# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_fdinfo.c

## Purpose
This file implements AMDGPU's per-file `/proc/<pid>/fdinfo` reporting through DRM's fdinfo printer. It exposes PASID, memory residency/accounting, evicted/requested memory, and engine runtime counters for a DRM file.

## Important APIs and Data Structures
The public entry point is `amdgpu_show_fdinfo(struct drm_printer *p, struct drm_file *file)`. It uses `struct amdgpu_fpriv`, `struct amdgpu_vm`, `struct amdgpu_mem_stats`, and an `amdgpu_ip_name[]` map from AMDGPU hardware IP indices to drm-usage-stats engine names.

## Control Flow
The function obtains file-private VM state, calls `amdgpu_vm_get_memory()` to fill placement statistics, and calls `amdgpu_ctx_mgr_usage()` to collect per-engine time. It prints the PASID, standard DRM memory stats for VRAM/GTT/system and AMDGPU private placements, legacy AMDGPU memory aliases, AMD-specific requested/evicted values, and nonzero engine times.

## Dependencies
The code depends on DRM printer/fdinfo infrastructure, DRM usage stats formatting, AMDGPU VM memory accounting, AMDGPU context manager usage accounting, and hardware IP enum values from the UAPI.

## Integration Points
`amdgpu_drv.c` wires this through `drm_driver.show_fdinfo` when CONFIG_PROC_FS is enabled. Userspace monitoring tools consume the keys documented by DRM usage stats, plus AMDGPU-specific keys such as `amd-evicted-vram`.

## Risks
The textual key names are ABI-like for monitoring tools; renames or unit changes can break parsers. The `amdgpu_ip_name[]` aliases multiple decode/encode generations to common names, so enum changes must update the table. Memory stats must remain synchronized with VM accounting semantics.

## Test and Build Signals
Build signals include CONFIG_PROC_FS and DRM fdinfo support. Runtime checks are reading `/proc/<pid>/fdinfo/<drm-fd>` during graphics/compute workloads, verifying KiB/ns units, nonzero engine counters, and stable output consumed by drm-usage-stats tooling.
