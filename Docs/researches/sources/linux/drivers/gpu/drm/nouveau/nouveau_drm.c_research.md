# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_drm.c

## Purpose
Acts as the top-level Nouveau DRM driver entry point: module parameters, PCI/platform probe, nvif client/device/MMU setup, global acceleration/display/TTM/SVM/dmem/debugfs/hwmon/LED lifecycle, runtime/system PM, client open/close, ioctls, fops, and driver registration.

## Important APIs/Data Structures
Key objects are `struct nouveau_drm`, global `driver_stub`, `driver_pci`, `driver_platform`, the PCI ID table, PM ops, ioctl table, and per-client `struct nouveau_cli`. Important functions include `nouveau_drm_device_new/init/fini/del/remove`, `nouveau_drm_probe/remove/shutdown`, PM suspend/resume/runtime callbacks, `nouveau_drm_open/postclose`, `nouveau_drm_ioctl`, `nouveau_platform_device_create`, and module init/exit.

## Control Flow
Module init applies modeset policy, creates module debugfs, registers platform/PCI drivers, DSM, and backlight hooks. PCI probe creates the nvkm device, removes conflicting framebuffer drivers, allocates the DRM wrapper, enables PCI, initializes Nouveau subsystems in order, registers DRM, and starts drm client setup. Device init builds the primary nvif client/MMU/VMM, VGA/TTM/BIOS/accel/display/debugfs/hwmon/SVM/dmem/LED, then enables runtime PM. Suspend evicts VRAM, idles channels, suspends fences and the nvif object tree; resume reverses that and triggers hotplug reprobe. Open creates a per-file client; close tears down ABI16 and client resources.

## Dependencies
Depends on Linux PCI/PM/aperture/VGA switcheroo/mmu_notifier/dynamic debug, DRM core/GEM/TTM/fbdev/ioctl, nvkm device constructors, nvif driver/device/MMU/FIFO/user/log classes, and nearly all Nouveau subsystems in this subset and adjacent files.

## Integration Points
This file sequences all other listed files: `nouveau_chan.c` for channels, `nouveau_bo.c` for TTM moves, `nouveau_display.c` and connector/DP code for KMS, `nouveau_debugfs.c` for diagnostics, and `nouveau_dmem.c` for SVM device memory. It exposes GEM/SVM/VM_BIND/EXEC ioctls through the DRM file operations.

## Risks
Subsystem ordering is critical on both init and unwind paths. Runtime PM interacts with connector probing, ioctls, open/close, and suspend/resume. Hot-unplug is explicitly not fully handled for lingering clients. Module parameters can disable modeset/accel/atomic/runpm and alter large parts of behavior. The shutdown path powers down PCI after suspend, so failures can affect kexec/reboot.

## Test/Build Signals
Build for PCI and platform configurations, debugfs on/off, SVM on/off, runtime PM on Optimus and non-Optimus systems, and atomic parameter enabled. Runtime checks include probe/remove, client open/close, all Nouveau ioctls, system suspend/resume, runtime autosuspend/resume, shutdown, DRM registration, fbdev/client setup, and clean module unload.
