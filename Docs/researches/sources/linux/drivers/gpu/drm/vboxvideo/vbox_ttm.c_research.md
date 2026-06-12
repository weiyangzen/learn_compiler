# Research: sources/linux/drivers/gpu/drm/vboxvideo/vbox_ttm.c

## Purpose
Initializes DRM VRAM memory management for the VirtualBox graphics BAR.

## Important APIs/Data Structures
- `vbox_mm_init()` sets write-combining for the PCI resource and calls `drmm_vram_helper_init()` with available VRAM size.

## Control Flow
- The helper reads PCI BAR base and length, attempts write-combining setup without failing on WC errors, then initializes the DRM VRAM helper over the usable VRAM range.

## Dependencies
- Depends on PCI resource helpers, architecture write-combining registration, DRM VRAM helper, and `vbox_private.available_vram_size` from hardware init.

## Integration Points
- Called by `vbox_pci_probe()` after `vbox_hw_init()` and before KMS object creation.

## Risks
- The memory manager must not include guest heap or VBVA command buffer regions removed from `available_vram_size`.

## Test/Build Signals
- Build signal is available DRM VRAM helpers; runtime signal is successful dumb buffer and framebuffer allocation from VRAM.
