# Research: sources/linux/drivers/gpu/drm/vboxvideo/vbox_drv.c

## Purpose
Implements the VirtualBox DRM PCI driver entry point, module metadata, power management hooks, and DRM driver descriptor.

## Important APIs/Data Structures
- `vbox_pci_probe()`, `vbox_pci_remove()`, and `vbox_pci_shutdown()` manage device lifetime.
- PM callbacks suspend/resume/freeze/thaw/poweroff through DRM mode config helper calls and PCI power state transitions.
- `drm_driver driver` advertises modeset, GEM, atomic, and cursor hotspot features with VRAM and fbdev TTM helper ops.

## Control Flow
- Probe checks HGSMI support, removes conflicting apertures, allocates `vbox_private`, enables PCI, initializes hardware, VRAM memory management, modes, IRQ, registers DRM, and sets up clients.
- Remove unregisters DRM, shuts down atomic state, then tears down IRQ, mode config, and hardware acceleration.

## Dependencies
- Depends on PCI, aperture helpers, DRM core, DRM atomic helpers, fbdev TTM helpers, and internal vbox init functions.

## Integration Points
- Registers the driver for PCI id `0x80ee:0xbeef` and ties together `vbox_main.c`, `vbox_ttm.c`, `vbox_mode.c`, and `vbox_irq.c`.

## Risks
- Probe unwind order must mirror initialization or leave IRQs/work/mode objects active.
- Suspend disables PCI after DRM suspend, so resume must restore PCI before DRM mode resume.

## Test/Build Signals
- Build signal is a loadable `vboxvideo` module; runtime signal is DRM device registration and fb/client setup inside a VirtualBox guest.
