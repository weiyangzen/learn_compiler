# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_perfmon.c

## Purpose
`etnaviv_perfmon.c` implements Etnaviv performance-monitor domain/signal enumeration, submit-time request validation, and counter sampling for 3D, 2D, and VG-capable cores.

## Important APIs/Data Structures
Internal structures are `struct etnaviv_pm_signal`, `struct etnaviv_pm_domain`, and `struct etnaviv_pm_domain_meta`. Public APIs are `etnaviv_pm_query_dom()`, `etnaviv_pm_query_sig()`, `etnaviv_pm_req_validate()`, and `etnaviv_perfmon_process()`. Sampling callbacks include direct profile reads, per-pixel-pipe profile reads, raw register reads, and HI cycle counter variants.

## Control Flow
Domain metadata is filtered by GPU feature bits. Query APIs iterate visible domains/signals and copy names/counts into UAPI structs. Submit validation indexes `doms_meta` by exec state, checks requested domain and signal bounds, and returns `-EINVAL` for invalid PMRs. Processing locates the selected domain/signal, calls its sample callback, and writes the sampled value into the mapped BO slot.

## Dependencies
It depends on `common.xml.h`, `state_hi.xml.h`, GPU identity feature bits, pixel-pipe count, and `gpu_read()`/`gpu_write()`. It assumes callers hold `gpu->lock` for sampling paths that change debug pixel-pipe selection.

## Integration Points
`etnaviv_gem_submit.c` validates and stores PMR requests. `etnaviv_gpu.c` executes pre/post perfmon sync points around submitted command buffers, temporarily disables clock gating for sampling, and writes sequence numbers for userspace synchronization.

## Risks
Perfmon domain indexing assumes exec-state values align with `doms_meta` ordering. Pixel-pipe selection must be reset to pipe zero to avoid hangs. The researched source contains a duplicated `&perf_reg_read` token in one TX signal initializer, a likely compile signal. BO offset handling also requires correct u32 indexing.

## Test/Build Signals
Build with Etnaviv perfmon UAPI structs available. Runtime signals include successful domain/signal enumeration, rejected invalid PMR requests, nonzero counter samples for active workloads, and no hangs after multi-pipe sampling.
