# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/fifo.h

## Purpose
Defines r535 FIFO, channel, context-promotion, constructed-falcon, and RC-triggered ABI payloads.

## Important APIs/data structures
Key structures include `NV2080_CTRL_FIFO_DEVICE_ENTRY`, `NV2080_CTRL_FIFO_GET_DEVICE_INFO_TABLE_PARAMS`, `ENGINE_INFO_TYPE`, `NV_CHANNELGPFIFO_ALLOCATION_PARAMETERS`, `NV_MEMORY_DESC_PARAMS`, `NVA06F_CTRL_BIND_PARAMS`, `NVA06F_CTRL_GPFIFO_SCHEDULE_PARAMS`, `NV2080_CTRL_GPU_PROMOTE_CTX_PARAMS`, and `rpc_rc_triggered_v17_02`.

## Control flow
The header is declarative. Runtime FIFO code queries engine tables, allocates GPFIFO channels with memory descriptors and flags, binds/schedules channels, promotes GR context buffers, and handles RC-triggered messages.

## Dependencies
Depends on `nvrm/nvtypes.h`, engine constants from `engine.h` at call sites, and bitfield helpers for `NVOS04`/internal flags.

## Integration points
`r570/fifo.c` fills `NV_CHANNELGPFIFO_ALLOCATION_PARAMETERS`, reads constructed falcon info, and decodes `rpc_rc_triggered_v17_02`. `r570/gr.c` uses `NV2080_CTRL_GPU_PROMOTE_CTX_PARAMS` indirectly through r535 GR promotion helpers.

## Risks
Channel allocation has many tightly packed flags and memory descriptors; wrong USERD index, aperture, cache attribute, VASpace handle, or privilege flag can break scheduling or isolation. The RC payload in this header is shorter than fields logged by r570 code, so ABI-version consistency is critical.

## Test/build signals
Build signal is FIFO/GR adapter compilation. Runtime signals include valid engine discovery, correct context buffer sizes, successful GPFIFO allocation, and useful RC fault logs.
