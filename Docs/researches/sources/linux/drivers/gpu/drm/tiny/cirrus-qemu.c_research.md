# Research: sources/linux/drivers/gpu/drm/tiny/cirrus-qemu.c

## Purpose
`cirrus-qemu.c` implements DRM support for the QEMU/Xen-emulated Cirrus Logic GD5446 VGA device. It is intentionally scoped to emulated hardware and programs only the minimum VGA/Cirrus registers needed for KMS display in virtual machines.

## Important APIs/Data Structures
`struct cirrus_device` embeds `struct drm_device`, the primary plane/CRTC/encoder/connector, and mapped VRAM/MMIO. Register helpers access sequencer, CRTC, graphics, and hidden DAC registers. The display pipeline uses shmem GEM, dirty framebuffer creation, shadow plane helpers, damage clipping, timer vblank, and virtual connector/encoder objects. Supported primary formats are RGB565, RGB888, and XRGB8888.

## Control Flow
`cirrus_pci_probe()` removes conflicting aperture users, enables PCI, requests all BARs, allocates the DRM device, maps VRAM and MMIO, initializes mode config, creates the pipe, registers DRM, and starts clients. Atomic CRTC enable programs mode timings through `cirrus_mode_set()` and unblanks the VGA attribute controller when I/O ports exist. Plane updates validate pitch and VRAM size, update format and pitch if they changed, then copy damaged shadow regions into VRAM.

## Dependencies
The driver depends on PCI BAR layout for Cirrus emulation, aperture handoff, DRM shmem and shadow helpers, VGA/Cirrus register headers, and common atomic/vblank helpers. It assumes memory-mapped VRAM and MMIO are available from BAR 0 and BAR 1.

## Integration Points
PCI matching is deliberately restricted to Cirrus GD5446 devices presented by QEMU/Qumranet or Xen. The connector is virtual and supplies fallback no-EDID modes with 1024x768 preferred. fbdev integration comes from `DRM_FBDEV_SHMEM_DRIVER_OPS`.

## Risks
The driver comments warn that the register programming is not suitable for real hardware. Mode validation is bounded by `CIRRUS_MAX_PITCH`, 4 MiB VRAM, and a fixed max height of 1024. The plane update path relies on shadow-buffer copies, which are simple but potentially costly. Format and pitch changes are programmed during update, so bad ordering around first scanout would show as blank or corrupted output.

## Test/Build Signals
Successful test signals include binding only to the intended QEMU/Xen IDs, DRM registration, framebuffer client startup, mode validation rejecting too-wide or too-large modes, and damage copies appearing in the guest display. Build coverage comes through the tiny DRM driver selection that compiles this PCI driver.
