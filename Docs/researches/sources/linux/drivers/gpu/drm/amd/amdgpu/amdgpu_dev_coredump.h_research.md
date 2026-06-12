# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_dev_coredump.h

## Purpose

This header declares AMDGPU devcoredump lifecycle APIs and, when enabled, defines the data structures used to snapshot GPU failure state for devcoredump formatting and sysfs export.

## Important APIs and Data Structures

- `AMDGPU_COREDUMP_VERSION` identifies the textual coredump format version.
- `struct amdgpu_coredump_ring` stores ring read/write pointers, ring index, and offset into copied ring dwords.
- `struct amdgpu_coredump_ib_info` stores an IB GPU address and size in dwords.
- `struct amdgpu_coredump_info` stores the full coredump snapshot: device pointer, reset task/time, VRAM-loss flags, timed-out ring, copied rings, formatted output, PASID, and flexible IB array.
- Public APIs are `amdgpu_coredump()`, `amdgpu_coredump_init()`, and `amdgpu_coredump_fini()`.

## Control Flow

The header is declarative. Runtime flow is: initialize work during device setup, call `amdgpu_coredump()` during timeout/reset handling, then flush work during teardown with `amdgpu_coredump_fini()`. When devcoredump is disabled, the C file provides no-op implementations.

## Dependencies

The header includes `amdgpu.h`, so it has broad AMDGPU type visibility. Structure definitions are guarded by `CONFIG_DEV_COREDUMP`; callers outside that guard should use only the public APIs and not inspect coredump internals.

## Integration Points

- Reset, hang, and scheduler timeout paths.
- Device init/fini paths.
- Linux devcoredump when enabled.
- Job, ring, VM, and task-info subsystems through the captured snapshot.

## Risks

- The flexible IB array uses `__counted_by(num_ibs)`, so allocation size must match `num_ibs`.
- `struct amdgpu_coredump_info` stores live device and ring pointers plus copied data; teardown must flush deferred work before those pointers become invalid.
- Conditional struct definitions can cause compile errors if code accesses internals without `CONFIG_DEV_COREDUMP`.

## Test and Build Signals

- Build with `CONFIG_DEV_COREDUMP=y` validates structure layout and formatter use.
- Build with it disabled validates that only API calls remain and no internals leak into callers.
- Runtime hang/reset tests validate that coredump objects are created, readable, and freed without leaks or stale pointer use.
