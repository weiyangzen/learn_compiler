# Research: sources/linux/drivers/gpu/drm/i915/i915_query.c

## Purpose
`i915_query.c` implements the `DRM_IOCTL_I915_QUERY` dispatcher. It returns variable-sized, typed information blobs to userspace for topology, engines, perf metric configs, memory regions, hardware config, geometry subslices, and GuC submission version.

## Important APIs/data structures
- Public entry point: `i915_query_ioctl`.
- Query handlers are stored in `i915_query_funcs[]`, indexed by `query_id - 1`.
- `copy_query_item` implements the common two-pass query convention: length zero returns required size, otherwise the user buffer is validated and the query header is copied in.
- Topology queries fill `struct drm_i915_query_topology_info` plus slice, subslice, and EU masks derived from `struct sseu_dev_info`.
- Engine queries fill `struct drm_i915_query_engine_info` and an array of `struct drm_i915_engine_info`.
- Perf config queries list config ids or copy OA config register arrays and UUIDs from `struct i915_oa_config`.
- Memory region queries fill `struct drm_i915_query_memory_regions` and `struct drm_i915_memory_region_info`.
- Hardware config and GuC submission queries return `intel_hwconfig` blobs and `drm_i915_query_guc_submission_version`.

## Control flow
- `i915_query_ioctl` validates top-level flags, iterates user query items, rejects query id zero or overflow, masks the function index with `array_index_nospec`, calls the selected handler when present, and writes the handler return value back into item length when it differs.
- Topology flow computes total blob size from max slices/subslices/EUs, supports length probing, writes a header, then copies slice, subslice, and EU masks to user memory.
- Geometry subslice flow is restricted to graphics version 12.55 and newer, decodes engine class/instance from item flags, requires a render engine, then returns the engine GT's geometry subslice mask.
- Engine info flow counts UABI engines, validates reserved fields, fills engine class/instance/capabilities/logical instance for each exposed engine, then updates `num_engines`.
- Perf config flow dispatches by `query_item->flags`: list configs, data by UUID, or data by id. It uses RCU/refcounted OA config lookup and copies either register counts or register/value pairs depending on user-provided counts.
- Memory region flow counts non-private regions, validates reserved fields, exposes probed sizes, and only exposes live unallocated sizes to `perfmon_capable` users.
- Hardware config and GuC submission handlers validate feature availability and return fixed or blob-sized data.

## Dependencies
- Uses Linux nospec and user-copy helpers.
- Depends on DRM print/debug, i915 device helpers, i915 perf config types/helpers, engine user lookup, SSEU mask copy helpers, memory region iteration, hwconfig storage, GuC submission version state, and UAPI query structs.
- Relies on `u64_to_user_ptr` from kernel UAPI helper infrastructure.

## Integration points
- The DRM ioctl table routes query requests to `i915_query_ioctl`.
- `i915_perf.c` owns the perf metrics idr and OA configs queried here.
- GT topology, engine enumeration, memory-region management, hwconfig loading, and GuC submission code provide backing data for specific query ids.
- Userspace drivers and tools can probe lengths first, allocate buffers, then repeat queries to retrieve data.

## Risks
- User-copy and variable-length handling are security-sensitive. Incorrect length calculations could cause overflows or partial copies.
- Query ids are user-controlled; `array_index_nospec` is necessary to avoid speculative out-of-bounds dispatch.
- Perf config list can change while being sized/copied, so the code uses retry allocation and RCU; mistakes can truncate or expose freed configs.
- Some data is privilege-gated, such as memory unallocated sizes and perf config access, and must remain consistent with perfmon policy.
- `query_item->flags` carries different meanings by query type, including an embedded engine class/instance for geometry subslices.

## Test/build signals
- Build coverage requires all UAPI query structs and backing i915 subsystems to be available.
- Query tests should verify length-probe behavior, invalid flags/reserved fields, invalid query ids, small buffers, bad user pointers, unsupported features returning `-ENODEV`, and successful data population.
- Perf query tests should cover config list/data by id/data by UUID, including dynamic config add/remove races.
