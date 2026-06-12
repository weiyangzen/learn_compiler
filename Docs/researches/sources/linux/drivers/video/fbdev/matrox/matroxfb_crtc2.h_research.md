# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_crtc2.h

## Purpose
This header defines the private state structure for the Matrox CRTC2 secondary framebuffer. It is shared between the CRTC2 implementation and code that needs to reference secondary-head state from the primary device.

## Important APIs and Data Structures
The central data structure is `struct matroxfb_dh_fb_info`. It embeds a secondary `struct fb_info`, registration/initialization flags, a pointer to the primary `struct matrox_fb_info`, video-memory and MMIO mapping descriptors, an `interlaced` flag, and a 16-entry pseudo-palette/cmap.

## Control Flow
The header contains no runtime control flow. `matroxfb_crtc2.c` allocates, initializes, registers, and frees this structure. `matroxfb_base.c` stores a pointer to it in `minfo->crtc2.info` and uses it when coordinating primary panning with the secondary head.

## Dependencies
It includes `linux/ioctl.h` and `matroxfb_base.h` for `vaddr_t`, `struct matrox_fb_info`, and fbdev types. The include guard is `__MATROXFB_CRTC2_H__`.

## Integration Points
The structure bridges the secondary fbdev instance with the primary Matrox device. Shared mappings point into the primary framebuffer/MMIO areas, while `video.offbase` identifies the secondary memory region inside the card's VRAM.

## Risks
The structure stores borrowed/shared resources, so ownership rules are external to the header and must be respected by `matroxfb_crtc2.c`. The `primary_dev` pointer must remain valid while the secondary framebuffer is registered. Incorrect `offbase` or `len_usable` values can make primary and secondary framebuffers overlap.

## Test and Build Signals
Build coverage is successful inclusion from CRTC2 and base code. Runtime validation is successful secondary framebuffer registration, correct memory split, safe deregistration, and primary/secondary panning coordination.
