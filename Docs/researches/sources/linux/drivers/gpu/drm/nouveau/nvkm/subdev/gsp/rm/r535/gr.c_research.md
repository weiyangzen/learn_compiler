# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/gr.c

## Purpose
`gr.c` implements R535 graphics context-buffer discovery, golden-context initialization, per-channel graphics context promotion, and graphics cleanup.

## Important APIs/Data Structures
`r535_gr_promote_ctx` builds `NV2080_CTRL_GPU_PROMOTE_CTX` entries and maps/allocates required context buffers. `r535_gr_get_ctxbuf_info` maps RM context-buffer IDs to Nouveau buffer IDs and attributes. `r535_gr_get_ctxbufs_and_zcull_info`, `r535_gr_oneinit`, `r535_gr_chan_new`, and `r535_gr_dtor` implement RM GR behavior. `r535_gr` exports the RM API.

## Control Flow
Oneinit creates a temporary golden channel and VMM, asks RM for context-buffer information, allocates/promotes golden buffers, allocates a 3D object to trigger RM golden context initialization, then frees the temporary channel. Per-channel construction promotes context buffers into the channel VMM, reusing global buffers where appropriate. Destructors unmap VMMAs and unref memories.

## Dependencies
It depends on RM GR structures, core memory, GSP, VMM, FIFO, NVKM GR internals, generated GR/VMM headers, and RM FIFO channel allocation.

## Integration Points
Generic RM GR construction calls these APIs to provide graphics engine behavior under GSP-RM.

## Risks
Context-buffer IDs, sizes, page shifts, and alignment are firmware-driven. Misinterpreting global versus per-channel buffers can leak state or break channel creation. Error paths must unmap and unref partially allocated buffers.

## Test/Build Signals
Runtime signal is successful GR oneinit, golden context creation, per-channel context promotion, and stable graphics object allocation.
