# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_perfcnt.c

## Purpose
Implements Panfrost performance-counter support for the legacy job-manager Mali driver. It owns the per-device counter state, exposes enable/disable and dump ioctls, allocates the GPU-visible sample buffer, programs the perfcnt registers, and bridges GPU interrupt completions into synchronous ioctl waits.

## Important APIs and Data Structures
`struct panfrost_perfcnt` stores the active GEM mapping, CPU buffer pointer, buffer size, owning `panfrost_file_priv`, mutex, and completion. `panfrost_ioctl_perfcnt_enable()` validates unstable ioctl access and counterset selection, then serializes enable or disable. `panfrost_ioctl_perfcnt_dump()` triggers a manual sample and copies the whole sample buffer to userspace. `panfrost_perfcnt_sample_done()` and `panfrost_perfcnt_clean_cache_done()` are interrupt callbacks used by GPU IRQ handling. Init/fini entry points are `panfrost_perfcnt_init()` and `panfrost_perfcnt_fini()`.

## Control Flow
Enable first rejects concurrent users, resumes runtime PM, creates a shmem GEM buffer, opens it on the caller file, obtains the file VM mapping, vmaps it, clears counters, cleans and invalidates caches, acquires an MMU address-space id, enables job-manager, shader, MMU/L2, and tiler counter blocks, and writes `GPU_PERFCNT_CFG` in manual mode. Dump writes the mapped GPU VA to `GPU_PERFCNT_BASE_LO/HI`, clears completion IRQs, sends `GPU_CMD_PERFCNT_SAMPLE`, waits for sample completion followed by cache-clean completion, then copies `perfcnt->buf` to userspace. Disable reverses register enables, unmaps/vunmaps the GEM, releases the AS id, drops mapping refs, and runtime-PM autosuspends.

## Dependencies
Depends on DRM shmem GEM helpers, Panfrost GEM mapping/open/close helpers, Panfrost MMU AS allocation, runtime PM, GPU register access from `panfrost_regs.h`, feature/model checks from `panfrost_features.h`, hardware issue checks from `panfrost_issues.h`, and UAPI structs from `drm/panfrost_drm.h`.

## Integration Points
The ioctl functions are called from the Panfrost DRM ioctl table. GPU interrupt handling must call `panfrost_perfcnt_sample_done()` on `GPU_IRQ_PERFCNT_SAMPLE_COMPLETED` and `panfrost_perfcnt_clean_cache_done()` on `GPU_IRQ_CLEAN_CACHES_COMPLETED`. `panfrost_perfcnt_close()` is a file cleanup hook that disables counters when the owning file exits.

## Risks
Only one file may own counters; misuse returns `-EBUSY` or `-EINVAL`. The completion wait uses one-second timeouts and can leave hardware partially configured on failures. Buffer sizing differs between v4 and newer layouts, so feature decoding mistakes can corrupt user-visible sample layout. HW issue `8186` requires temporarily disabling tiler counters around enable, making ordering important. Cache-clean completion is required before copying data to userspace.

## Test and Build Signals
Build coverage requires `CONFIG_DRM_PANFROST` and successful inclusion of Panfrost GEM/MMU symbols. Runtime signals include perfcnt enable/dump ioctl success, rejection of invalid countersets, timeout-free GPU interrupt completion, and clean disable on file close. No standalone self-test is present in this file.
