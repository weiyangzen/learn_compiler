# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_drv.c

## Purpose
`mgag200_drv.c` is the PCI/DRM driver core for Matrox G200 devices. It owns the module parameter, DRM driver object, PCI ID table, PCI probe/remove/shutdown paths, common PCI option writes, VRAM probing, BAR mapping/preinitialization, and common device setup.

## Important APIs/Data Structures
- Module parameter: `mgag200_modeset`.
- Public helpers: `mgag200_init_pci_options()`, `mgag200_probe_vram()`, `mgag200_device_probe_vram()`, `mgag200_device_preinit()`, and `mgag200_device_init()`.
- `mgag200_driver` defines atomic, GEM, and modeset features with shmem and fbdev helpers.
- `mgag200_pciidlist` maps Matrox PCI IDs to `enum mga_type` values.
- `mgag200_pci_driver` supplies probe/remove/shutdown callbacks and is registered through `drm_module_pci_driver_if_modeset()`.

## Control Flow
Probe removes conflicting apertures, enables the PCI device, dispatches by `enum mga_type` to a variant-specific `*_device_create()` constructor, registers the DRM device, and initializes DRM clients with XRGB8888. Variant constructors call the shared preinit/device-init helpers and then set up mode config and pipelines. Remove unregisters the DRM device and shuts down atomic state; shutdown only performs atomic helper shutdown.

## Dependencies
The file depends on PCI, aperture conflict removal, DRM core, DRM managed helpers, shmem GEM/fbdev support, and variant constructors declared in `mgag200_drv.h`. It also uses register constants from `mgag200_reg.h` through the driver header.

## Integration Points
Every variant source integrates through the PCI probe switch and `mgag200_device_init()`. Mode-setting code consumes `mdev->info`, `mdev->funcs`, `mdev->vram`, `mdev->rmmio`, and `rmmio_lock` initialized here. Kconfig/Makefile decide whether this file is built.

## Risks
- VRAM probing writes test patterns into mapped VRAM and assumes restored contents and address aliasing behavior are safe.
- BAR mapping differs when write-combine is disabled; performance and RT behavior depend on Kconfig.
- PCI ID dispatch must stay synchronized with variant constructors and object list.
- `drm_client_setup_with_fourcc()` forces XRGB8888 partly to work around G200ER 24 bpp issues; changing this affects fbdev/client defaults.

## Test/Build Signals
Build signals include all variant constructors resolving and `mgag200.o` linking. Runtime signals include successful PCI probe for each listed ID, valid BAR/VRAM mappings, DRM device registration, framebuffer console setup, and clean remove/shutdown.
