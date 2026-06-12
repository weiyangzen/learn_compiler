# Research: sources/linux/include/uapi/drm/ethosu_accel.h

## Purpose

`ethosu_accel.h` defines the DRM accelerator UAPI for Arm Ethos-U NPUs. It exposes device queries, GEM buffer creation and mapping, command-stream buffer creation, buffer waits, and job submission to the NPU scheduler.

## Important APIs/Data Structures

- `enum drm_ethosu_ioctl_id` assigns stable command IDs for `DEV_QUERY`, `BO_CREATE`, `BO_WAIT`, `BO_MMAP_OFFSET`, `CMDSTREAM_BO_CREATE`, and `SUBMIT`.
- `enum drm_ethosu_dev_query_type` currently exposes `DRM_ETHOSU_DEV_QUERY_NPU_INFO`.
- `struct drm_ethosu_npu_info` reports `id`, `config`, and `sram_size`; macros extract architecture, product, version, and status fields from encoded IDs.
- `struct drm_ethosu_dev_query` uses a query `type`, caller-provided `size`, and `pointer` to support extensible query structs.
- `enum drm_ethosu_bo_flags` currently defines `DRM_ETHOSU_BO_NO_MMAP`.
- `struct drm_ethosu_bo_create`, `drm_ethosu_bo_mmap_offset`, and `drm_ethosu_bo_wait` manage GEM buffer allocation, mmap offset lookup, and absolute-timeout waiting.
- `struct drm_ethosu_cmdstream_bo_create` creates immutable command-stream BOs from user data.
- `struct drm_ethosu_job` references one command BO, requested SRAM usage, and up to `ETHOSU_MAX_REGIONS` region BO handles.
- `struct drm_ethosu_submit` points to an array of jobs and provides a job count.
- `DRM_IOCTL_ETHOSU()` builds ioctl numbers, with public `DRM_IOCTL_ETHOSU_*` constants using `DRM_IOWR`.

## Control Flow

A typical client queries NPU info, creates regular BOs for tensor regions, optionally creates a CPU-mappable BO or requests mmap offsets, creates a command-stream BO from prepared command data, then submits one or more `drm_ethosu_job` records. Jobs within a submit are scheduled in dependency order by the kernel, and tasks in a job are executed sequentially on the same core to preserve SRAM residency. BO wait lets userspace synchronize with the last submit affecting a buffer.

## Dependencies

The header includes `drm.h` for DRM ioctl macros and fixed-width UAPI types. It follows DRM accel conventions under `DRM_COMMAND_BASE` and uses explicit `__u32`, `__u64`, and `__s64` fields for ABI stability.

## Integration Points

- DRM accel device nodes expose the `DRM_IOCTL_ETHOSU_*` ioctls.
- GEM buffer handles from this API integrate with standard DRM mmap and object lifetime handling.
- Userspace runtime libraries for Ethos-U compile networks into command streams and region BO lists consumed by `DRM_IOCTL_ETHOSU_SUBMIT`.
- Scheduler and fence integration is reflected by BO wait semantics rather than explicit syncobj objects in this header.

## Risks

- IOCTL IDs and query types must only be appended; reordering or reuse would break userspace.
- Query extensibility depends on correct `size`/`pointer` handling and zero-compatible future fields.
- `DRM_ETHOSU_BO_NO_MMAP`, `flags`, and `pad` fields must be validated so reserved bits cannot acquire accidental ABI meaning.
- `jobs` and command-stream `data` are user pointers carried as `__u64`; compat handling and bounds checks are critical.
- `ETHOSU_MAX_REGIONS` is fixed at 8, so runtimes must reject or split graphs requiring more concurrent regions.

## Test/Build Signals

- Header build tests should validate ioctl numbers and struct layouts for 32-bit and 64-bit userspace.
- Driver tests should cover query with null pointer, undersized query buffers, BO create/mmap/wait, command-stream BO creation, multi-job submit, invalid handles, invalid flags, and overlarge region/job counts.
- Runtime integration tests should verify that submitted jobs complete and BO waits observe the expected fence state.
