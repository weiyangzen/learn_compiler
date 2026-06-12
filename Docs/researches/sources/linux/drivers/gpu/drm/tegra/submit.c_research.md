# Research: sources/linux/drivers/gpu/drm/tegra/submit.c

## Purpose
This file implements the new Tegra DRM channel submit ioctl. It copies userspace gather command streams into DMA memory, resolves mapped GEM buffers into Host1x IOVAs, patches relocations, validates gather words with the firewall, builds a `host1x_job`, handles syncpoints and DRM syncobjs, submits the job, and releases mappings when Host1x finishes with the job.

## Important APIs/Data Structures
- `struct gather_bo` wraps a temporary DMA allocation as a `host1x_bo` so Host1x can pin and submit copied gather data.
- `struct tegra_drm_submit_data` records mappings used by the job so references survive until job release.
- `submit_copy_gather_data()` allocates and fills the gather BO from `drm_tegra_channel_submit.gather_data_ptr`.
- `submit_process_bufs()` copies `drm_tegra_submit_buf` entries, gets mapping references, and applies relocation writes into the gather.
- `submit_create_job()` copies command descriptors, creates a `host1x_job`, attaches syncpoint state, adds gathers and waits, and enforces at least one gather.
- `tegra_drm_ioctl_channel_submit()` is the ioctl entry point and orchestrates locking, syncobj waits, gather preparation, job creation, pinning, memory-context/stream-ID setup, runtime PM, submission, and post-fence return.

## Control Flow
Submission begins by looking up the channel context under the file-private lock. If `syncobj_in` is supplied, the code waits up to ten seconds for its fence. If `syncobj_out` is supplied, the syncobj is looked up for later replacement.

The gather words are copied from userspace into a DMA allocation. Buffer descriptors are copied with size and count checks, each mapping ID is looked up from the context xarray, and the relocation target is written into the copied gather data. Command descriptors are then copied; gather commands validate reserved fields, maximum gather size, gather overflow, and firewall acceptance before adding gathers to the Host1x job. Wait commands add absolute or relative syncpoint waits, with relative waits constrained to the job syncpoint.

After command construction, the job is pinned, optional stream-ID offsets and memory contexts are attached, the engine is runtime-resumed, and the job release hook is installed. `host1x_job_submit()` submits to hardware, `args->syncpt.value` receives the end threshold, and `syncobj_out` is replaced with a Host1x fence if requested. Error paths unwind pinned jobs, memory contexts, mapping references, syncobj refs, gather BO refs, and allocated job data.

## Dependencies
The file depends on Host1x job, BO, channel, syncpoint, fence, stream-ID, and memory-context APIs; DRM file and syncobj APIs; Linux DMA allocation/mapping, scatterlist, kref, nospec, overflow checking, usercopy, and runtime PM helpers; and local Tegra DRM GEM, UAPI, and firewall validation declarations.

## Integration Points
`uapi.c` creates the channel contexts, mappings, and syncpoints consumed here. `submit.h` exposes the submit-data types and firewall validation prototype. Engine clients provide `tegra_drm_client` callbacks for stream-ID offsets and memory-context support. Host1x owns the final execution and calls `release_job()` when job references drain. Userspace observes completion through returned syncpoint thresholds and optional DRM syncobjs.

## Risks
The relocation writer has a TODO for validating `target_offset` against mapped-buffer bounds, so malformed offsets can produce out-of-range IOVAs even though gather offsets are bounded. The file holds the file-private mutex across potentially slow fence waits, user copies, allocation, pinning, runtime PM, and submission, which can serialize unrelated operations on the same DRM file. `dma_fence_wait_timeout()` treats any nonzero return as success in this code path, so negative errors and positive completion need careful interpretation if changed. Firewall validation is essential because gather data is userspace supplied. Cleanup depends on the transition where `job_data` becomes owned by `job->release`; mistakes there would leak or double-release mapping references.

## Test/Build Signals
Build signals include availability of Host1x job/fence/memory-context APIs, DRM syncobj support, and the firewall validator. Runtime signals include accepted submits with at least one gather, rejected invalid flags/reserved fields/mapping IDs/syncpoints, correct relocation patching, successful syncobj-in waits and syncobj-out fence replacement, returned syncpoint thresholds, runtime-PM balanced on success and failure, and mapping references released after job completion.
