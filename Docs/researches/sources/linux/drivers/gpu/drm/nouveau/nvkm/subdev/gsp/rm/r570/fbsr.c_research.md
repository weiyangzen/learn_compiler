# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/fbsr.c

## Purpose
Implements r570 framebuffer save/restore suspend and resume support around GSP-RM-owned VRAM state and Nouveau BAR instance memory.

## Important APIs/data structures
Exports `r570_fbsr` as `struct nvkm_rm_api_fbsr`. Uses `NV2080_CTRL_INTERNAL_FBSR_INIT_PARAMS`, internal FIFO scheduling toggle params, `gsp->sr.fbsr`, `gsp->sr.meta`, BAR1/BAR2 VMMs, and Nouveau instance-memory boot/list objects.

## Control flow
Suspend disables active channel scheduling, saves preserved instance objects, disables BAR2, allocates system scatter-gather memory sized for RM heap/reserved/VGA workspace, creates an RM memory list, and sends `INTERNAL_FBSR_INIT`. Resume restores boot BAR2 page tables through BAR0, re-enables BAR2, flushes BAR2, restores remaining objects through BAR2, flushes BAR1, resumes channel scheduling, then calls shared r535 resume cleanup.

## Dependencies
Depends on instance memory, BAR, GSP, MMU/VMM, r535 FBSR helper functions, `nvrm/fbsr.h`, and `nvrm/fifo.h`.

## Integration points
Called from `r535_gsp_fini()` during suspend and `r535_gsp_init()` during resume through the RM API table.

## Risks
Ordering is critical: BAR2 must be disabled after saving and restored before BAR2-backed allocations are loaded. Channel scheduling toggle errors are not always fatal on resume. Size calculation must cover all RM-owned allocations.

## Test/build signals
Build signal is successful r570 FBSR compilation. Runtime signals include successful suspend allocation/init, preserved instance-memory contents, BAR flushes, and working channels after resume.
