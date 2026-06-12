# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_buf.h

## Purpose

This header declares the GuC reusable-buffer API and cleanup classes. It lets GuC clients reserve short-lived suballocations, access CPU pointers, flush/sync data, and pass GPU addresses to firmware commands.

## Important APIs/Data Structures

- Cache lifecycle: `xe_guc_buf_cache_init()` and `xe_guc_buf_cache_init_with_size()`.
- Capacity and reservation: `xe_guc_buf_cache_dwords()`, `xe_guc_buf_reserve()`, and `xe_guc_buf_from_data()`.
- Lifetime and validation: `xe_guc_buf_release()` and inline `xe_guc_buf_is_valid()`.
- Access/sync: `xe_guc_buf_cpu_ptr()`, `xe_guc_buf_sync_read()`, `xe_guc_buf_flush()`, `xe_guc_buf_gpu_addr()`, and `xe_guc_cache_gpu_addr_from_ptr()`.
- `DEFINE_CLASS(xe_guc_buf, ...)` and `DEFINE_CLASS(xe_guc_buf_from_data, ...)` provide cleanup-scope reservation helpers.

## Control Flow

The inline validation path treats NULL and errno pointers as invalid. Cleanup classes reserve on declaration and call `xe_guc_buf_release()` automatically when the object leaves scope. Callers normally reserve, check validity, write through the CPU pointer, flush, pass the returned GPU address to GuC, and rely on cleanup or explicit release.

## Dependencies

The header depends on Linux cleanup support, errno helpers, and the private type definitions in `xe_guc_buf_types.h`.

## Integration Points

GuC opt-in features and ADS scheduler policy updates use this header to build small firmware payloads. Other GuC clients can use it anywhere a firmware command needs a temporary GPU-visible buffer.

## Risks

The API does not enforce the reserve-check-flush sequence. A caller that skips `xe_guc_buf_is_valid()` may dereference an error suballocation, and a caller that passes `xe_guc_buf_gpu_addr()` without flushing may expose stale data. Cleanup classes are convenient but require code paths to keep the buffer in scope until the GuC command has consumed the payload.

## Test/Build Signals

Build checks validate the cleanup class declarations against implementation signatures. Kunit tests are pulled in by `xe_guc_buf.c` under `CONFIG_DRM_XE_KUNIT_TEST`. Runtime signals are successful CT commands that consume buffer-backed payloads.
