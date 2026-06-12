# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c

## Purpose
This is the AMDGPU DRM PCI driver entry point. It declares the PCI ID table and module parameters, registers the `pci_driver`, owns probe/remove/shutdown, wraps DRM file operations and IOCTL dispatch with runtime PM, and wires the KMS and partition `drm_driver` instances.

## Important APIs and Data Structures
Key objects are `amdgpu_kms_pci_driver`, `amdgpu_kms_driver`, `amdgpu_partition_driver`, `amdgpu_ioctls_kms`, `amdgpu_pm_ops`, and the large module-parameter surface controlling ASIC support, VM, reset, display, RAS, KFD, power, and debug behavior. Publicly visible helpers include `amdgpu_drm_ioctl()` and `amdgpu_file_to_fpriv()`.

## Control Flow
`amdgpu_init()` initializes shared sync, ACPI/ATPX, KFD, tainting for overdrive, then registers the PCI driver. `amdgpu_pci_probe()` filters unsupported or experimental hardware, resolves SI/CIK ownership against radeon, allocates the DRM device, enables PCI, loads KMS, registers DRM/XCP/KFD clients, sets up fbdev/debugfs, and enables runtime PM. Remove and shutdown paths unplug DRM, recover/check RAS EEPROM state, unload KMS, suspend hardware, and disable PCI. File release drains eviction/user queues before delegating to `drm_release()`.

## Dependencies
This file sits at the top of the AMDGPU stack and calls into KMS device load/unload, ACPI, ATPX, KFD, XCP partitioning, RAS, GMC, debugfs, VM/user queue, PCI error recovery, DRM core, PCI core, runtime PM, and many IOCTL handlers from other AMDGPU units.

## Integration Points
The `drm_driver` advertises GEM, render, modeset, atomic, syncobj, fbdev, PRIME import, dumb-buffer operations, fdinfo, and AMDGPU-specific IOCTLs. The `file_operations` table is the userspace entry for open, flush, release, mmap, poll/read, fdinfo, and IOCTLs. PCI IDs and module parameters determine whether this driver binds devices at all.

## Risks
Probe error unwinding is sensitive because partial KMS, DRM, XCP, KFD, runtime PM, and PCI state must stay consistent. Runtime suspend refuses active displays, user queues, and non-empty rings; missing one of those checks can suspend live work. The IOCTL wrapper depends on balanced runtime PM references. Changes to module defaults can alter device ownership with radeon or expose experimental ASIC paths.

## Test and Build Signals
Build signals are kernel compilation with DRM_AMDGPU, DRM_AMDGPU_SI/CIK variants, CONFIG_COMPAT, CONFIG_PROC_FS, suspend, runtime PM, and KFD enabled/disabled. Runtime signals include successful module load, PCI probe in dmesg, `/dev/dri` nodes, fbdev setup, IOCTL smoke tests, suspend/resume, runtime autosuspend, hot-unplug/unbind, and debugfs/sysfs creation without probe rollback warnings.
