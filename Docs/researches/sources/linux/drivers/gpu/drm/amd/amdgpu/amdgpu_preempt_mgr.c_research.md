# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_preempt_mgr.c

## Purpose

`amdgpu_preempt_mgr.c` implements the TTM resource manager for AMDGPU preemptible memory placement. It is intentionally a dummy/accounting manager: it tracks total usage for `AMDGPU_PL_PREEMPT` resources without allocating real address ranges or enforcing a practical hardware limit.

## Important APIs/data structures

- Public lifecycle: `amdgpu_preempt_mgr_init` and `amdgpu_preempt_mgr_fini`.
- Sysfs show path: `mem_info_preempt_used_show` exposes current preemptible memory usage in bytes.
- TTM manager callbacks: `amdgpu_preempt_mgr_new` allocates a `ttm_resource`, initializes it, and sets `start` to `AMDGPU_BO_INVALID_OFFSET`; `amdgpu_preempt_mgr_del` finalizes and frees it.
- `amdgpu_preempt_mgr_func` wires the callbacks into TTM.
- Uses `adev->mman.preempt_mgr` as the manager instance.

## Control flow

Initialization sets the manager as TT-backed, assigns callbacks, initializes it with a nominal size of `1 << 30`, creates the `mem_info_preempt_used` device sysfs file, registers it as the TTM driver manager for `AMDGPU_PL_PREEMPT`, and marks it used.

Allocation through TTM calls `amdgpu_preempt_mgr_new`, which only allocates bookkeeping and leaves the resource offset invalid. Freeing through TTM calls `amdgpu_preempt_mgr_del`.

Finalization marks the manager unused, evicts all resources, removes the sysfs file if the device kobject is still alive, cleans up the manager, and unregisters the driver manager slot.

## Dependencies

- TTM resource manager API and `ttm_resource` lifecycle helpers.
- AMDGPU memory-manager state under `adev->mman`.
- Device sysfs helpers and `sysfs_emit`.
- `AMDGPU_BO_INVALID_OFFSET` from the BO layer.

## Integration points

- `amdgpu_bo_placement_from_domain` selects `AMDGPU_PL_PREEMPT` when a GTT-domain BO has `AMDGPU_GEM_CREATE_PREEMPTIBLE`.
- Sysfs consumers can read `mem_info_preempt_used` to observe total preemptible allocation usage.
- TTM uses this manager when validating BO placement into `AMDGPU_PL_PREEMPT`.

## Risks

- The manager does not allocate real ranges; users must not assume `res->start` is a usable GPU address.
- Finalization returns early if eviction fails, leaving sysfs and manager cleanup for a later attempt.
- The nominal manager size is fixed at 1 GiB; because the manager is accounting-only, changing it may affect reported capacity semantics rather than physical allocation.
- Sysfs file creation failure aborts init before registering the manager.

## Test/build signals

- Build requires TTM resource-manager APIs and the AMDGPU private placement id.
- Runtime signals include the presence of `/sys/.../mem_info_preempt_used`, successful creation of preemptible BOs, and `ttm_resource_manager_usage` changes.
- Teardown should be tested with outstanding preemptible allocations to exercise the eviction failure path.
