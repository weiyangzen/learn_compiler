# Research: sources/linux/drivers/gpu/drm/radeon/radeon_drv.c

## Purpose
`radeon_drv.c` is the Linux module and PCI/DRM driver entry point for Radeon KMS. It defines module parameters, PCI ID matching, support handoff between Radeon and AMDGPU for SI/CIK chips, probe/remove-facing DRM setup, power-management callbacks, ioctl dispatch, file operations, DRM ioctl table, and module init/exit.

## Important APIs and Data Structures
- Module globals such as `radeon_modeset`, `radeon_dpm`, `radeon_runtime_pm`, `radeon_vm_size`, `radeon_use_pflipirq`, `radeon_si_support`, and `radeon_cik_support` are exposed through `module_param_named()`.
- `radeon_pci_probe()` allocates the DRM/Radeon device, enables PCI, calls KMS load, registers the DRM device, and starts DRM client setup.
- `radeon_pm_ops` provides system sleep, hibernate, runtime suspend/resume, and runtime idle hooks.
- `radeon_drm_ioctl()` wraps `drm_ioctl()` with runtime-PM get/put.
- `radeon_ioctls_kms[]` maps Radeon GEM, CS, INFO, tiling, VA, OP, and USERPTR ioctls to implementation functions.
- `kms_driver` is the central `struct drm_driver`; `radeon_kms_pci_driver` binds it to PCI.

## Control Flow
Module init disables modeset when firmware-only DRM drivers are requested and the user did not force Radeon, rejects `modeset=0`, registers ATPX support, and registers the PCI driver. Probe checks chip support policy, defers for switcheroo when needed, removes conflicting aperture drivers, allocates a devm DRM device embedding `struct radeon_device`, enables PCI, calls `radeon_driver_load_kms()`, registers the DRM device, selects an initial client framebuffer format for tiny VRAM/RN50 cases, and invokes `drm_client_setup()`.

System PM callbacks delegate to `radeon_suspend_kms()` and `radeon_resume_kms()`. Runtime PM only allows PX devices: idle refuses active CRTCs, suspend powers down polling and PCI state, and resume restores PCI state and KMS hardware. Ioctl dispatch keeps the device runtime-active for userspace commands and routes compat command ioctls through the same wrapper for driver commands.

## Dependencies
The file depends on Linux module, PCI, runtime PM, aperture, VGA switcheroo, MMU notifier, and DRM core APIs. Internally it includes Radeon KMS, TTM, PRIME, device, and driver headers. It calls `radeon_driver_load_kms()`, `radeon_driver_unload_kms()`, GEM/ioctl implementations, CS/INFO handlers, suspend/resume helpers, ATPX functions, and fbdev driver ops defined elsewhere.

## Integration Points
This is the point where userspace enters the driver through device files and ioctls. It connects PCI IDs from `radeon_PCI_IDS` to `radeon_device.c` initialization through `radeon_driver_load_kms()`. The ioctl table references `radeon_gem.c`, command submission, info, and VM handlers. Runtime PM interacts with display activity from `radeon_display.c` and PX state from device/switcheroo code.

## Risks
SI/CIK support selection must match AMDGPU build options and module parameters or devices may bind to the wrong driver or no driver. Runtime PM state transitions are restricted to PX; applying them to non-PX devices is explicitly rejected. `radeon_drm_ioctl()` must always balance runtime PM references even on errors. The ioctl table preserves legacy non-KMS commands as invalid ops while exposing KMS commands; ABI changes here can break userspace.

## Test and Build Signals
Build should cover `CONFIG_COMPAT`, `CONFIG_DRM_AMDGPU`, `CONFIG_DRM_AMDGPU_SI`, `CONFIG_DRM_AMDGPU_CIK`, and runtime PM configurations. Runtime signals include module parameter parsing, successful PCI probe, `radeon kernel modesetting enabled` log, correct SI/CIK binding decisions, working GEM/CS ioctls under runtime PM, and runtime suspend refusal while a CRTC is active.
