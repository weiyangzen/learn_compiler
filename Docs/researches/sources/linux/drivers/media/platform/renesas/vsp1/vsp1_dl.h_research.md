# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_dl.h

## Purpose
This header exposes the VSP1 display-list API used by entity, video, DRM, and VSPX code to build register programming batches.

## Important APIs/data structures
It forward-declares display-list body, body pool, list, manager, and extended command types. `struct vsp1_dl_ext_cmd` exposes the extended command opcode, flags, command bodies, command DMA address, private data memory, and data DMA address. Frame-end flags identify completed, writeback, and internal-notification events.

## Control flow
Callers create a manager, get display lists or bodies, write register entries into bodies, add bodies/chains, and commit the list with frame-end flags. Interrupt handlers call `vsp1_dlm_irq_frame_end()` to advance list state.

## Dependencies
It depends only on Linux types and VSP1 structure forward declarations, with implementation in `vsp1_dl.c`.

## Integration points
Entity `configure_*` callbacks receive `struct vsp1_dl_list *` and `struct vsp1_dl_body *` from pipeline code. CLU/LUT use body pools for table payloads. DRM uses completion flags that must stay synchronized with public DU status definitions.

## Risks
The header exposes enough of `vsp1_dl_ext_cmd` for callers to fill command data, so misuse can corrupt extended display-list payloads. The frame-end flag comment warns about synchronization with external media API constants.

## Test/build signals
Build signals are successful type resolution across all VSP1 components. Runtime signals include valid display-list commits and expected frame-end callback status bits.
