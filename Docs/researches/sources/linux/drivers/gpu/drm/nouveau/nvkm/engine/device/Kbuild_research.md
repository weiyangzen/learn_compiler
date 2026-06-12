# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/Kbuild

## Purpose
This Kbuild fragment includes the NVKM device-layer implementation files in the Nouveau build.

## Important APIs/Data Structures
- The fragment appends `acpi.o`, `base.o`, `ctrl.o`, `pci.o`, `tegra.o`, and `user.o` to `nvkm-y`.

## Control Flow
There is no runtime control flow. The file controls which device-layer translation units are compiled and linked into the driver.

## Dependencies
The fragment depends on the surrounding Nouveau/NVKM Kbuild infrastructure collecting `nvkm-y`. Each listed object corresponds to a source file in `engine/device`.

## Integration Points
This file is the build-level integration point for device construction, platform-specific device wrappers, control objects, ACPI notification handling, and user-visible device objects.

## Risks
Removing any listed object can break link-time references from the wider driver. Adding a new device transport or user object requires a matching Kbuild entry or it will compile only if included elsewhere.

## Test/Build Signals
Kernel build output should include all six objects. Link errors involving `nvkm_device_ctor`, `nvkm_device_pci_new`, `nvkm_device_tegra_new`, `nvkm_udevice_sclass`, or `nvkm_control_oclass` point to this fragment or dependent declarations.
