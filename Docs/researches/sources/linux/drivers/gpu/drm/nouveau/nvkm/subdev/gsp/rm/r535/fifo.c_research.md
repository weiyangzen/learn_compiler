# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/fifo.c

## Purpose
`fifo.c` implements R535 RM-backed FIFO, channel, runlist, engine binding, recovery, and constructed-Falcon context sizing.

## Important APIs/Data Structures
Important functions include `r535_chan_alloc`, `r535_chan_ramfc_write`, `r535_gr_ctor`, `r535_flcn_bind`, `r535_fifo_xlat_rm_engine_type`, `r535_fifo_ectx_size`, `r535_fifo_runl_ctor`, and `r535_fifo_new`. Function tables include `r535_chan`, CE/GR/Falcon `nvkm_engn_func`, `r535_runl`, and `r535_fifo`.

## Control Flow
FIFO construction allocates CHID/CGID allocators, queries RM's device info table, creates runlists, translates RM engine types into NVKM engine types/instances, creates RM engines, and attaches engines to runlists. Channel allocation builds `NV_CHANNELGPFIFO` parameters with GPFIFO, USERD, method buffer, runqueue, privilege, and VMM details. Recovery callbacks map RM RC notifications to NVKM channel errors.

## Dependencies
It depends on FIFO channel/runlist internals, GSP and VMM RM objects, MMU, VFN, GR, generated FIFO/engine headers, and RM GPU metadata.

## Integration Points
It is the R535 bridge between RM's engine/runlist model and Nouveau's FIFO/channel abstractions. Generic RM engine wrappers and graphics context promotion depend on its channel allocation API.

## Risks
Engine-type translation must be complete and correct. CHID reservation and USERD indexing are hard limits. Method-buffer allocation/free and graphics context references must be balanced. Skipping unsupported SW or lone GRCE engines changes exposed engine topology.

## Test/Build Signals
Runtime signals include successful runlist discovery, channel creation, constructed-Falcon context sizes populated, RC notifications producing channel errors, and clean channel teardown.
