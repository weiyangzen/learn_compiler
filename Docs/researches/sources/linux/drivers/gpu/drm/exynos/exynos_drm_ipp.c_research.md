# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_ipp.c

## Purpose
This file implements the shared Exynos DRM Image Post Processing framework. It registers IPP hardware modules, exposes resource/capability/limit ioctls, validates userspace processing tasks, resolves GEM buffers to DMA addresses, schedules tasks, handles blocking/nonblocking completion, and sends IPP events.

## Important APIs/data structures
- Global `ipp_list` and `num_ipp` track registered processors.
- `exynos_drm_ipp_register()` and `exynos_drm_ipp_unregister()` manage processor registration.
- Resource ioctls enumerate IPPs, formats, capabilities, and limits.
- `struct exynos_drm_ipp_task` represents one source/destination transform operation.
- `struct exynos_drm_ipp_buffer` stores UAPI buffer/rect data, format info, GEM refs, and DMA addresses.
- `exynos_drm_ipp_task_done()` completes active tasks, schedules next work, wakes waiters, and optionally schedules async cleanup.
- `exynos_drm_ipp_commit_ioctl()` is the main userspace task submission path.

## Control flow
Subdrivers register an IPP instance during component bind. Userspace first enumerates resources and format limits, then submits a commit with packed parameter blocks. The commit path validates flags, resolves the IPP, allocates a task, copies user parameters according to `exynos_drm_ipp_params_maps`, checks rectangles, capabilities, formats, buffer sizes, alignment, scaling, and rotation, then gets GEM references and DMA addresses. Test-only requests stop after validation. Real requests optionally reserve an event, queue the task, and either return immediately for nonblocking work or wait on `done_wq` for blocking completion. Completion invokes hardware-specific callbacks indirectly through the scheduler and sends events only on successful tasks.

## Dependencies
This file depends on DRM file/event/fourcc/mode/blend APIs, Linux user copy helpers, Exynos UAPI structures, Exynos GEM helpers, and `exynos_drm_ipp.h`. Hardware-specific backends such as FIMC and GSC supply formats, limits, and commit/abort callbacks.

## Integration points
`exynos_drm_drv.c` exposes the IPP ioctls. FIMC and GSC register with this framework. GEM references protect buffers while hardware runs. DRM events integrate nonblocking completion with userspace event polling.

## Risks
The task parser accepts a variable-size userspace parameter stream, so offset/size validation is critical. Alignment checks assume alignments are powers of two because they use bit masking. The global IPP list has no explicit lock in ioctl paths; comments rely on component serialization for modifications, so hot-unplug assumptions matter. Blocking waits can be interrupted, causing abort and cleanup paths to run concurrently with hardware completion.

## Test/build signals
Build coverage requires `CONFIG_DRM_EXYNOS_IPP` for real ioctls and disabled-build stubs from the header otherwise. Runtime signals include correct two-pass resource queries, rejection of invalid flags/formats/rectangles/limits, test-only validation, blocking commit completion, nonblocking event delivery, and clean abort on interrupted wait.
