# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/fbsr.c

## Purpose
`fbsr.c` implements R535 framebuffer save/restore support for suspend, plus an instmem wrapper that disables zeroing under RM-managed memory.

## Important APIs/Data Structures
`struct fbsr_item` records VRAM regions to preserve. `struct fbsr` tracks region list, total sysmem size, temporary RM client/device objects, memory handles, and sysmem offsets. `r535_fbsr_memlist` creates RM memory-list objects. `r535_fbsr_suspend` and `r535_fbsr_resume` are exported through `r535_fbsr`.

## Control Flow
Suspend builds a list of preserved instmem, boot instmem, and GSP non-WPR heap regions, sizes a sysmem scatter-gather backup, creates temporary RM client/device objects, sends an FBSR init control, then sends each VRAM region to RM. Resume frees the sysmem buffer because RM has restored contents. Cleanup tears down temporary objects and list entries on both success and failure.

## Dependencies
It depends on instmem internals, GSP memory/scatter-gather helpers, generated FBSR/RPC headers, RM allocation/control helpers, and NVKM memory metadata.

## Integration Points
It plugs into the RM API's suspend/resume path and into instmem construction through `r535_instmem_new`.

## Risks
Incorrect region sizing or ordering can lose VRAM state across suspend. Scatter-gather PTE construction assumes page-aligned lengths. Temporary RM object cleanup must run on all error paths.

## Test/Build Signals
Runtime signal is successful suspend FBSR region registration, successful resume with freed backup sysmem, and no preserved-instmem corruption.
