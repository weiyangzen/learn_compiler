# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/vga.c

## Purpose
Provides low-level VGA port and indexed-register access helpers for Nouveau display code across pre-NV50 and NV50+ GPUs. It abstracts MMIO address differences, VGA CRTC lock/unlock, and legacy CR44 owner selection.

## Important APIs and Data Structures
Key APIs are `nvkm_rdport`, `nvkm_wrport`, indexed helpers `nvkm_rdvgas`, `nvkm_wrvgas`, `nvkm_rdvgag`, `nvkm_wrvgag`, `nvkm_rdvgac`, `nvkm_wrvgac`, generic indexed helpers `nvkm_rdvgai` and `nvkm_wrvgai`, plus `nvkm_lockvgac`, `nvkm_rdvgaowner`, and `nvkm_wrvgaowner`. Important data is carried by `struct nvkm_device`, `device->card_type`, and `device->chipset`.

## Control Flow
Port reads and writes first branch on NV50+ hardware, where VGA ports map under `0x601000`. Older hardware distinguishes AR/INP0/CR ports under the per-head `0x601000` range from MISC/SR/GR ports under `0x0c0000`, with pre-NV40 forcing head 0 for common-register access. Indexed helpers write the index port then read or write the data port. Locking writes either CRTC index `0x1f` or `0x3f` depending on generation. Owner helpers read or write CR44, with special chipset `0x11` handling for tied heads and lockup avoidance.

## Dependencies
The only include is `subdev/vga.h`, which supplies device declarations and MMIO helper prototypes. It depends on the broader device model for card type and chipset classification.

## Integration Points
These helpers are shared by legacy display, VGA arbitration, and mode-setting paths that need direct VGA register access. The owner selection behavior matters for pre-NV40 dual-head programming and for restoring VGA state during init/fini sequences.

## Risks
Risks are concentrated in hardware-specific address selection and special chipset `0x11` behavior. Incorrect owner selection can make register reads target the wrong head, and tied-head mode can produce surprising values. The default return value of `0x00` for unsupported ports may hide misuse unless callers validate port sets.

## Test and Build Signals
Build signals are simple: the file must compile with `subdev/vga.h` and MMIO helpers. Runtime signals are correct VGA register save/restore on legacy GPUs, no lockups on chipset `0x11`, and stable behavior across NV40/NV50 address-map boundaries.
