# Research: sources/linux/drivers/gpu/drm/tiny/bochs.c

## Purpose
`bochs.c` is the DRM driver for the Bochs/QEMU stdvga DISPI interface and related Simics/unknown PCI IDs. It provides atomic modesetting, a virtual connector, EDID probing from QEMU MMIO, and shadow-buffer uploads into emulated framebuffer memory.

## Important APIs/Data Structures
`struct bochs_device` embeds the DRM device plus MMIO or I/O-port state, framebuffer mapping, DISPI mode state, and a primary plane/CRTC/encoder/connector. Register access is split between VGA byte helpers and DISPI word helpers that choose MMIO when available or I/O ports otherwise. The DRM pipeline uses shmem GEM, shadow plane helpers, dirty framebuffer creation, timer vblank helpers, and `drm_scanout_buffer` support for panic scanout.

## Control Flow
`bochs_pci_probe()` removes conflicting aperture users, enables the PCI device, allocates `bochs_device`, calls `bochs_load()`, registers DRM, and starts clients. `bochs_hw_init()` maps the register BAR or reserves I/O ports, validates the DISPI ID, maps VRAM write-combined, and detects optional QEMU extension registers. `bochs_kms_init()` creates the plane, CRTC, virtual encoder, virtual connector, EDID property, and vblank. Mode setting programs DISPI registers for X/Y/BPP/virtual size; plane updates copy damaged shadow regions into VRAM, set base offset, and select host byte order through QEMU extension registers.

## Dependencies
The driver depends on PCI, `CONFIG_HAS_IOPORT` when MMIO register access is absent, aperture handoff, DRM shmem GEM helpers, shadow-plane damage tracking, EDID helpers, and VGA register definitions from `<video/vga.h>`.

## Integration Points
PCI IDs match QEMU stdvga (`1234:1111` with Qumranet subdevice), generic `1234:1111`, and Simics (`4321:1111`). Module parameters control modeset enablement and fallback preferred resolution (`defx`, `defy`). PM suspend/resume routes through DRM mode-config helpers.

## Risks
Framebuffer size from PCI and DISPI can disagree; the driver logs and truncates to the smaller size. I/O-port fallback is unavailable on platforms without `CONFIG_HAS_IOPORT`. Format handling is limited to XRGB8888/BGRX8888 for endian control. Mode validation prevents memory overflow but assumes XRGB8888 pitch for the check. Shadow copies can be expensive for large damaged regions.

## Test/Build Signals
Probe logs should show the Bochs ID and framebuffer size. EDID detection logs `Found EDID data blob` when QEMU exposes one. Runtime validation includes successful fbdev client setup, mode changes within VRAM limits, damage updates appearing in the virtual display, and suspend/resume restoring modes.
