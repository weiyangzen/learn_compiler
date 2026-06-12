# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_bo_list.c

## Purpose
This file implements AMDGPU BO-list creation, update, lookup, reference management, and ioctl handling. BO lists let userspace submit a prioritized set of buffer objects for command submission, while separating userptr BOs so they can be handled specially.

## Important APIs/Data Structures
- Public helpers are `amdgpu_bo_list_create()`, `amdgpu_bo_list_get()`, `amdgpu_bo_list_put()`, `amdgpu_bo_create_list_entry_array()`, and `amdgpu_bo_list_ioctl()`.
- Static cleanup helpers are `amdgpu_bo_list_free_rcu()`, `amdgpu_bo_list_free()`, `amdgpu_bo_list_entry_cmp()`, and `amdgpu_bo_list_destroy()`.
- Limits define maximum priority 32, 33 priority buckets, and maximum 128K entries.
- `struct amdgpu_bo_list` contains an RCU head, kref, special GDS/GWS/OA BO pointers, `first_userptr`, entry count, mutex, and flexible entry array.
- Each entry stores the BO reference, optional BO VA, clamped priority, HMM range pointer, and invalidation flag.

## Control Flow
- Userspace BO-list input is copied by `amdgpu_bo_create_list_entry_array()`, either as a same-size array with `vmemdup_array_user()` or field-compatible entries using per-entry `copy_from_user()` when userspace entry size differs.
- BO-list creation allocates a flexible list, looks up each GEM handle, refs the BO, verifies userptr BOs belong to `current->mm`, places ordinary BOs at the front and userptr BOs from the back, records special resource-domain BOs, totals size for tracing, sorts ordinary BOs by priority, initializes the mutex, and returns the list.
- The ioctl switches on create/destroy/update. Create allocates an IDR handle, destroy removes the handle and drops the list reference, and update creates a new list then atomically replaces the IDR entry and drops the old list.
- Reference lookup uses RCU and `kref_get_unless_zero()` so command submission can safely acquire lists while destroy/update may race.
- Final put unrefs every BO and schedules RCU freeing of the list and mutex.

## Dependencies
- Depends on DRM GEM object lookup and handles, AMDGPU BO refs/unrefs/size/domain metadata, IDR list handles in `amdgpu_fpriv`, Linux sort, userspace copy helpers, RCU, kref, and AMDGPU tracepoints.
- The structure layout and iteration macros are declared in `amdgpu_bo_list.h`.

## Integration Points
- The AMDGPU BO-list ioctl calls `amdgpu_bo_list_ioctl()` to create/update/destroy BO-list handles for a DRM file.
- Command submission obtains BO lists with `amdgpu_bo_list_get()`, locks or iterates entries, handles userptr entries starting at `first_userptr`, and drops references with `amdgpu_bo_list_put()`.
- GDS/GWS/OA special BO pointers give command submission fast access to global data share, global wave sync, and ordered append resources.

## Risks
- Userptr BOs from another mm are rejected; relaxing that check would create cross-process memory access hazards.
- The array is partitioned from both ends while reading input; cleanup must free both ordinary and userptr regions correctly on partial failure.
- Update creates the replacement before `idr_replace()`, so error paths must put the new list without disturbing the old one.
- RCU/kref ordering is required to avoid use-after-free during concurrent lookup and destroy.
- Userspace compatibility path copies only `min(bo_info_size, kernel_size)` bytes and zero-fills the rest; new fields must have safe zero defaults.

## Test/Build Signals
- Runtime ioctl coverage should include create, update, destroy, invalid operation, invalid BO handle, over-limit entry count, userptr from wrong mm, same-size and smaller userspace entry formats, and concurrent lookup/destroy.
- Tracepoints `trace_amdgpu_bo_list_set()` and `trace_amdgpu_cs_bo_status()` can confirm list construction and total BO size.
- Build coverage depends on core DRM/AMDGPU command submission code including this implementation.
