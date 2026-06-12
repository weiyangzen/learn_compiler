# Research: sources/linux/include/drm/drm_module.h

## Purpose
`drm_module.h` declares module registration helpers for DRM PCI and platform drivers. These helpers behave like standard bus module macros but refuse to bind when DRM firmware drivers should be the only active display drivers.

## Important APIs/Data Structures
- `drm_pci_register_driver()` checks `drm_firmware_drivers_only()` before calling `pci_register_driver()`.
- `drm_module_pci_driver()` wraps `module_driver()` for PCI DRM drivers.
- `drm_pci_register_driver_if_modeset()` and `drm_module_pci_driver_if_modeset()` provide a deprecated modeset-parameter gate.
- `drm_platform_driver_register()` gates platform driver registration the same way.
- `drm_module_platform_driver()` wraps `module_driver()` for platform DRM drivers.

## Control Flow
At module init, the generated `module_driver()` code calls the DRM-specific registration wrapper. The wrapper checks global DRM firmware-driver-only state and optional modeset parameter, returning `-ENODEV` when the driver should stay disabled. On module exit, the corresponding bus unregister function runs.

## Dependencies
The header includes Linux PCI and platform device APIs plus `drm_drv.h` for `drm_firmware_drivers_only()`.

## Integration Points
It integrates DRM driver modules with PCI/platform bus registration, global DRM boot/runtime policy around firmware drivers, and the standard Linux module init/exit mechanism.

## Risks
Each `module_driver()` macro can be used only once per module because it defines module init/exit. The `if_modeset` helper is deprecated and has special `-1` default semantics. Drivers with complex initialization must use explicit `module_init()`/`module_exit()` instead of these macros.

## Test/Build Signals
Build requires PCI or platform driver support and module infrastructure. Tests can compile tiny PCI/platform users of the macros, verify registration returns `-ENODEV` when firmware-only policy applies, verify modeset parameter behavior for `0`, `-1`, and enabled values, and ensure unregister paths still call bus unregister.
