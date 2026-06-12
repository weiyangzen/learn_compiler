# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/handles.h

## Purpose
`handles.h` reserves hard-coded Nouveau object handles used by the NV50 display code for sync buffers, VRAM contexts, window framebuffer contexts, and CRC contexts.

## Important APIs/data structures
The file defines `NV50_DISP_HANDLE_SYNCBUF`, `NV50_DISP_HANDLE_VRAM`, `NV50_DISP_HANDLE_WNDW_CTX(kind)`, and `NV50_DISP_HANDLE_CRC_CTX(head, i)`. These are not NVIDIA-assigned handles; they are local unique identifiers used when creating NVIF DMA/context objects.

## Control flow
There is no control flow. The macros are expanded during channel and context creation, mainly from `disp.c` and `wndw.c`.

## Dependencies
This header has only include-guard dependencies. The CRC macro expects a `head` expression with `head->base.index`.

## Integration points
`nv50_dmac_create()` uses the sync and VRAM handles, including fake handles on Blackwell where CTXDMAs are not used. `nv50_wndw_ctxdma_new()` uses the window context handle keyed by framebuffer kind.

## Risks
Handle collisions can bind the wrong object or make enable-state tests unreliable. The Blackwell fake-handle behavior relies on nonzero handle checks elsewhere, so changing these constants has behavioral impact even without real NVIF objects.

## Test/build signals
Build coverage catches macro syntax issues. Runtime signals include successful display channel creation and scanout from multiple framebuffer kinds without context DMA allocation failures.
