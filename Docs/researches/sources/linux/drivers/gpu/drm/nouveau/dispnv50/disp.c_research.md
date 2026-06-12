# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/disp.c

## Purpose
`disp.c` is the NV50 display KMS coordinator. It creates the display object, allocates the shared notifier/semaphore buffer, builds DRM encoders/connectors/CRTCs from NVIF output inventory, manages EVO DMA channels, and drives the atomic commit sequence for heads, planes, outputs, MST, audio, HDMI, and runtime power.

## Important APIs/data structures
Key exported APIs are `nv50_dmac_create()`, `nv50_dmac_destroy()`, `nv50_real_outp()`, `nv50_mstm_service()`, `nv50_mstm_remove()`, `nv50_mstm_detect()`, and `nv50_display_create()`. Internal structures include `nv50_mstc`, `nv50_msto`, and the `nv50_outp_atom` records queued on `nv50_atom.outp`. The file also publishes `disp50xx_modifiers[]` and `disp90xx_modifiers[]` for framebuffer format modifier support.

## Control flow
Channel setup starts with `nv50_chan_create()` class matching and `nv50_dmac_create()` push-buffer allocation, optional VRAM placement, and sync/VRAM DMA context creation. `nv50_display_create()` initializes mode config hooks, creates core display control, chooses modifiers and cursor limits, creates output encoders by output type, then creates heads and optional MST encoders. Atomic check builds output enable/disable work, validates MST bandwidth, and asks helpers to validate CRTC/plane state. Atomic commit tail disables old heads/planes/outputs, optionally flushes the core, enables outputs and heads, assigns windows, updates planes, commits window and core channels, waits for notifiers, sends vblank events, and releases runtime PM.

## Dependencies
The file depends on the listed `disp.h`, `atom.h`, `core.h`, `head.h`, `wndw.h`, and `handles.h` contracts, plus DRM atomic, connector, DP MST, HDMI, SCDC, vblank, fb-helper, component, runtime PM, and NVIF object/event/push interfaces. It calls generation-specific core output function tables for DAC, SOR, and PIOR control.

## Integration points
It is the entry point used by `nouveau_display(dev)` for NV50-family KMS creation, init, fini, and destruction. It integrates with `head.c` through `nv50_head_create()`, with plane code through window update and notifier helpers, with output helpers through encoder helper callbacks, with MST through DRM DP MST topology callbacks, and with HDA through the DRM audio component.

## Risks
Atomic ordering is hardware-sensitive: output disable, head state, window ownership, and notifier release must occur in the expected sequence. Push buffers in system memory can fail on Pascal large physical addresses, motivating the VRAM push-buffer policy. MST state uses staged payload part1/part2 calls and may leak display IDs or payload state if cleanup is skipped. Runtime PM references and vblank events must stay balanced across blocking and nonblocking commits.

## Test/build signals
Build signals are compile coverage of NVIF class constants and DRM helper API signatures. Runtime signals include successful display creation, no `core notifier timeout` or plane timeout messages, stable modesets across DP/HDMI/LVDS/DAC/PIOR, MST hotplug and bandwidth changes, audio ELD notification, and format modifier selection matching chipset generation.
