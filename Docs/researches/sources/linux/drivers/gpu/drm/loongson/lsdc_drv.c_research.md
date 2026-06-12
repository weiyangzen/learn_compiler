# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_drv.c

## Purpose
Main PCI DRM driver for Loongson display controllers. It defines the DRM driver, PCI probe/remove/shutdown, KMS mode configuration, modeset construction, VRAM discovery, DRM/TTM/GEM device creation, IRQ setup, client setup, and power-management callbacks.

## Important APIs/Data Structures
Important objects are `lsdc_drm_driver`, `lsdc_mode_config_funcs`, `lsdc_pci_driver`, and `lsdc_pm_ops`. Key functions include `lsdc_modeset_init()`, `lsdc_mode_config_init()`, `lsdc_get_dedicated_vram()`, `lsdc_create_device()`, `lsdc_pci_probe()`, and suspend/resume helpers.

## Control Flow
PCI probe selects a descriptor by PCI ID, sets DMA mask, enables the device, creates the DRM device, maps VRAM through the companion GPU BAR, removes conflicting firmware framebuffers, initializes TTM and GEM, maps DC MMIO, initializes mode config and display pipes, starts polling, optionally initializes vblank and shared IRQ, registers DRM, and starts clients. Suspend freezes mode config, unpins VRAM BOs, evicts VRAM, saves PCI state, and powers down; resume restores PCI state and resumes mode config.

## Dependencies
Depends on PCI, VGA arbitration, aperture removal, DRM atomic/KMS/fbdev/GEM TTM helpers, vblank, local module parameter, descriptors, GEM, and TTM helpers.

## Integration Points
This file ties together all Loongson subsystems: chip descriptor functions, KMS pipes, planes, outputs, I2C, IRQ, GEM/TTM memory, debugfs, and module registration.

## Risks
VRAM discovery assumes the companion GPU is at function 6:0 and its BAR2 describes VRAM. Error unwinding relies on managed resources for many objects. Suspend unpins all VRAM BOs by walking the GEM object list, so object tracking must be accurate. Shared IRQ handling is only requested when vblank is enabled.

## Test/Build Signals
Build signal is PCI driver registration and link against local KMS/GEM/TTM units. Runtime signals include supported PCI IDs binding, DRM registration, VRAM size log, IRQ registration when enabled, and successful fbdev/client setup.
