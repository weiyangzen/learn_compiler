# Research: sources/linux/include/uapi/drm/etnaviv_drm.h

## Purpose

`etnaviv_drm.h` defines the DRM UAPI for Vivante GPUs supported by the Etnaviv driver. It covers GPU capability queries, GEM allocation and CPU synchronization, command-stream submission with relocations or softpin addresses, fence waits, userptr import, and performance-monitor discovery.

## Important APIs/Data Structures

- `struct drm_etnaviv_timespec` is an ABI-safe absolute monotonic timeout representation.
- `ETNAVIV_PARAM_*` constants query GPU model, revision, feature words, stream/register/thread/core counts, buffer limits, softpin start address, and product/customer/ECO IDs.
- `struct drm_etnaviv_param` carries `pipe`, `param`, and a `value`.
- GEM structs include `drm_etnaviv_gem_new`, `drm_etnaviv_gem_info`, `drm_etnaviv_gem_cpu_prep`, `drm_etnaviv_gem_cpu_fini`, `drm_etnaviv_gem_userptr`, and `drm_etnaviv_gem_wait`.
- BO/cache flags include `ETNA_BO_CACHED`, `ETNA_BO_WC`, `ETNA_BO_UNCACHED`, `ETNA_BO_FORCE_MMU`, and cache-mask constants.
- Submit structs include `drm_etnaviv_gem_submit_bo`, `drm_etnaviv_gem_submit_reloc`, `drm_etnaviv_gem_submit_pmr`, and `drm_etnaviv_gem_submit`.
- Submit flags include no implicit sync, input/output fence fd, and softpin mode; BO flags describe read/write usage.
- Pipe IDs are `ETNA_PIPE_3D`, `ETNA_PIPE_2D`, and `ETNA_PIPE_VG`.
- Wait and PM structs include `drm_etnaviv_wait_fence`, `drm_etnaviv_pm_domain`, and `drm_etnaviv_pm_signal`.
- Public ioctls map command IDs to `DRM_IOCTL_ETNAVIV_*` macros, mostly using `DRM_IOWR` for in/out structs and `DRM_IOW` for pure input waits/fini.

## Control Flow

The usual flow is: query GPU capabilities for a selected pipe, allocate or import GEM buffers, prepare CPU access with `GEM_CPU_PREP` when needed, build command streams, list every referenced BO in the submit BO table, optionally provide sorted relocations and performance-monitor requests, and submit work. The kernel returns a fence sequence and can also import/export sync through fence FDs. Userspace waits either on a fence sequence or on a specific GEM object, using absolute monotonic timeout values. In softpin mode, userspace owns GPU virtual address placement through the `presumed` field.

## Dependencies

The header includes `drm.h` for ioctl macros, GEM handle conventions, and fixed-width types. It is self-contained otherwise. The compatibility note at the top is a dependency on DRM ioctl zero-extension behavior for safely appending fields.

## Integration Points

- Mesa/Gallium Etnaviv userspace consumes GPU parameter queries and command submission contracts.
- GEM handles integrate with DRM mmap and implicit synchronization; explicit sync integrates through fence FDs in submit flags.
- Performance-monitor query structs expose domains and signals for profiling tools.
- Softpin support integrates with userspace GPU virtual address managers that also consume `ETNAVIV_PARAM_SOFTPIN_START_ADDR`.

## Risks

- Relocations must be sorted by increasing `submit_offset`; unsorted entries are documented as `EINVAL`.
- UAPI structs must avoid native pointers and preserve field alignment for compat userspace.
- Appending fields only works if zero remains a backward-compatible meaning and output-only additions are acceptable to old userspace.
- Softpin makes userspace responsible for GPU VA conflicts; a bad presumed address fails submission.
- Cache and CPU prep/fini misuse can expose stale data or unnecessary synchronization stalls.
- `ETNA_MAX_PIPES` and pipe IDs are fixed assumptions for userspace dispatch.

## Test/Build Signals

- Compile tests should verify ioctl constants and structure layout on 32-bit and 64-bit targets.
- Driver tests should cover get-param for valid/invalid pipes, GEM allocation flags, mmap offsets, CPU prep/fini timeouts, userptr validation, submit relocation ordering, fence FD import/export, softpin failure paths, fence wait status, and PM domain/signal iteration.
- Userspace integration should run command streams on 2D/3D/VG where supported and verify synchronization through both BO waits and fence waits.
