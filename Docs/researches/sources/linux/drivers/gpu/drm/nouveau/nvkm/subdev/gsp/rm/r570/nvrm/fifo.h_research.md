# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/fifo.h

## Purpose
Defines R570 FIFO/channel ABI structures for GPFIFO channel allocation, kernel-channel flags, runqueue/thread options, channel recovery notifications, constructed falcon queries, and active-channel scheduling controls.

## Important APIs/Data Structures
Key structures include `NV_MEMORY_DESC_PARAMS`, `NV_CHANNEL_ALLOC_PARAMS`, `NV_CHANNELGPFIFO_ALLOCATION_PARAMETERS`, `rpc_rc_triggered_v17_02`, `NV2080_CTRL_GPU_GET_CONSTRUCTED_FALCON_INFO_PARAMS`, and `NV2080_CTRL_CMD_INTERNAL_FIFO_TOGGLE_ACTIVE_CHANNEL_SCHEDULING_PARAMS`. It also defines many `NVOS04_FLAGS_*` and `NV_KERNELCHANNEL_ALLOC_INTERNALFLAGS_*` bitfields.

## Control Flow
FIFO users fill channel-allocation structures, attach memory descriptors, set privilege/security/userd/runqueue flags, and send them through RM allocation or control RPCs. Recovery messages from RM are decoded through the RPC notification structure.

## Dependencies
Depends on `nvrm/nvtypes.h` and channel/FIFO code that can translate Nouveau channel state into RM fields.

## Integration Points
Feeds GSP FIFO channel creation and recovery handling, plus constructed falcon discovery for engines controlled through RM.

## Risks
Flag overlap is high; secure-channel, VPR, privilege, userd index, and GSP-owned bits must be set deliberately. Bad memory descriptors or runqueue flags can break channel startup or recovery.

## Test/Build Signals
Compile-time signals come from FIFO RM code using these structures. Runtime signals include successful GPFIFO allocation, channel scheduling toggles, recovery events decoded into Nouveau channel IDs, and stable workload submission.
