# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/fifo.c

## Purpose
Implements r570 FIFO RM API support for GPFIFO channel allocation, engine type translation, constructed-falcon context sizing, reserved CHIDs, and RC-triggered fault handling.

## Important APIs/data structures
Exports `r570_fifo` as `struct nvkm_rm_api_fifo`. Uses `NV_CHANNELGPFIFO_ALLOCATION_PARAMETERS`, `NV_MEMORY_DESC_PARAMS`, `NVOS04_FLAGS_*`, `NV_KERNELCHANNEL_ALLOC_INTERNALFLAGS_*`, `NV2080_CTRL_GPU_GET_CONSTRUCTED_FALCON_INFO_PARAMS`, and `rpc_rc_triggered_v17_02`.

## Control flow
`r570_chan_alloc()` fills a physical GPFIFO channel allocation with GP FIFO location, privilege, runqueue, fixed USERD page/index, VASpace handle, engine type, instance/userd/ramfc/method-buffer descriptors, and notifier policy. `r570_fifo_ectx_size()` reads constructed falcon info and copies context buffer sizes to matching runlist engines. `r570_fifo_xlat_rm_engine_type()` maps RM engine types to Nouveau type, instance, and NV2080 engine type. RC-triggered messages are logged and forwarded to r535 FIFO recovery.

## Dependencies
Depends on RM, MMU, FIFO channel/runlist internals, `nvhw/drf.h`, `nvrm/fifo.h`, and `nvrm/engine.h`.

## Integration points
GR scrubber setup calls this `.chan.alloc` path. GSP async message registration routes `RC_TRIGGERED` events to the `.rc_triggered` callback.

## Risks
Channel allocation packs many security and scheduling flags. USERD packing assumes eight CHIDs per USERD page. Engine translation must stay synchronized with r570 firmware-supported engine enums.

## Test/build signals
Build signal is successful r570 FIFO compilation. Runtime signals include correct engine discovery, valid context sizes, successful channel allocation, reserved CHID behavior, and useful RC fault recovery logs.
