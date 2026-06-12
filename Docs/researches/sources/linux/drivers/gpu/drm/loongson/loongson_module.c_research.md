# Research: sources/linux/drivers/gpu/drm/loongson/loongson_module.c

## Purpose
Provides module parameters and module init/exit for the Loongson DRM driver.

## Important APIs/Data Structures
Defines module parameters `modeset` and `vblank`; exports global `loongson_vblank`; registers and unregisters `lsdc_pci_driver` from `loongson_module.h`.

## Control Flow
Module init rejects loading when modeset is explicitly disabled or firmware-only graphics drivers are requested, otherwise it registers the PCI driver. Exit unregisters the PCI driver.

## Dependencies
Depends on PCI core, video nomodeset handling, module parameter macros, and the PCI driver defined in `lsdc_drv.c`.

## Integration Points
Controls whether the rest of the driver can bind to PCI devices and whether hardware vblank support is requested by `lsdc_drv.c` during KMS setup.

## Risks
`loongson_vblank` is a global policy switch; disabling it changes CRTC vblank capability and IRQ setup. Modeset defaults to `-1`, so only `0` disables through the parameter check.

## Test/Build Signals
Build signal is module init/exit registration. Runtime signals include driver refusing load under nomodeset and PCI probe only after successful registration.
