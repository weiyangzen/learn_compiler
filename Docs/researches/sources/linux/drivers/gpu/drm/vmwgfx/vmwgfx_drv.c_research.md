# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_drv.c

## Purpose
`vmwgfx_drv.c` is the top-level VMware SVGA DRM driver entry point. It defines the DRM ioctl table, PCI device binding, module parameters, device load/unload sequencing, SVGA enable/disable, power-management transitions, file operations, DRM driver metadata, PCI probe/remove, and debugfs resource manager setup.

## Important APIs and Data Structures
- `vmw_ioctls[]` maps vmwgfx private DRM ioctls to handlers for parameters, BOs, cursor bypass, overlays, contexts, surfaces, execbuf, fences, presentation, layout, shaders, sync CPU, host messages, and mksstats.
- `vmw_pci_id_list[]` binds SVGA2 and SVGA3 PCI ids.
- Module parameters tune DMA/IOMMU behavior and mode filtering: `restrict_iommu`, `force_coherent`, `restrict_dma_mask`, and `assume_16bpp`.
- `vmw_driver_load()` performs most device initialization and resource manager setup.
- `vmw_driver_unload()` performs the reverse teardown path.
- `vmw_request_device()`/`vmw_release_device_early()`/`vmw_release_device_late()` manage active SVGA/FIFO/command resources.
- `vmw_probe()` allocates `struct vmw_private`, calls load, registers DRM, enables SVGA, starts clients, and creates debugfs entries.
- `vmwgfx_supported()` checks whether the current platform/hypervisor is supported.
- `vmw_svga_enable()` and `vmw_svga_disable()` toggle SVGA/VRAM availability.

## Control Flow
PCI probe removes conflicting apertures, enables the PCI device, allocates the DRM-private structure, stores it in PCI driver data, and calls `vmw_driver_load()`. Driver load initializes software context, locks, PCI BAR mappings, SVGA version, resource idrs/lists, waitqueues, capability bitmaps, VKMS, DMA mode, memory limits, TTM object and buffer management, IRQ/fence manager, VRAM manager, devcaps, GMR/MOB managers, shader model selection, KMS, overlay, and active device/FIFO state. On success it registers a PM notifier and probe then registers DRM, increments FIFO resource usage, enables SVGA, starts generic DRM clients, and initializes debugfs.

Unload unregisters the PM notifier, frees software command context, disables SVGA, cleans VKMS/KMS/overlay, releases GMR/MOB/sys/devcaps/VRAM/TTM/device/fence/IRQ/object resources, destroys resource idrs, and clears mksstats. Error labels in `vmw_driver_load()` unwind the partial initialization in reverse order.

Power-management freeze suspends KMS, releases pinned BOs, evicts resources, tears down active device state, swaps out TTM BOs, refuses hibernation if FIFO-backed resources remain, disables SVGA, and releases late device state. Restore redetects SVGA version, reacquires device state, enables SVGA, brings fences back up, clears suspend locking, and resumes KMS if needed. Simple suspend/resume use PCI power-state save/restore.

## Dependencies
This file depends on the DRM core, DRM client setup, GEM/TTM helpers, PCI APIs, DMA mapping APIs, Linux PM/module infrastructure, architecture hypervisor checks, vmwgfx BO/fence/FIFO/KMS/overlay/context/surface/resource/mob/cmdbuf/devcaps/mksstat subsystems, and SVGA register definitions through `vmwgfx_drv.h`.

## Integration Points
The DRM core enters through `drm_module_pci_driver(vmw_pci_driver)`, `vmw_probe()`, file operations, and the ioctl table. KMS integration is through `vmw_kms_init()`, `vmw_kms_close()`, `vmw_kms_suspend()`, `vmw_kms_resume()`, and `vmw_kms_lost_device()`. Memory management integrates with TTM via `ttm_device_init()`, range managers, GMR/MOB managers, and vmwgfx BO driver callbacks. Command submission integrates through FIFO/device request and command-buffer manager setup. Capability export integrates by creating devcaps before shader model and userspace query paths need them.

## Risks
- Initialization ordering is delicate: devcaps, MOB managers, KMS, overlay, FIFO, fences, and command buffers each have matching unwind requirements.
- `vmw_device_fini()` uses a busy wait on `SVGA_REG_BUSY` after `SVGA_REG_SYNC`, so device misbehavior can hang teardown.
- `vmw_pm_freeze()` must evict active resources before hibernation; remaining FIFO resources force `-EBUSY` and require partial reinitialization.
- `vmw_svga_disable()` intentionally calls `vmw_kms_lost_device()` outside an ideal SVGA lock order to avoid lock inversion, leaving a known race with concurrent modesets.
- `vmw_generic_ioctl()` has special permission behavior for `EXECBUF` and `UPDATE_LAYOUT`; changing ioctl definitions can break ABI or authorization assumptions.
- DMA mode and mask choices depend on module parameters, memory encryption, architecture word size, and host capabilities; regressions can disable 3D or break BO visibility.

## Test and Build Signals
Build signals include successful module compilation across SVGA2/SVGA3, CONFIG_COMPAT, x86/arm64/other architecture branches, and mksstats configurations. Runtime signals include PCI probe/remove, DRM device registration, basic modeset, 3D capability reporting, BO allocation, execbuf/fence ioctls, suspend/resume, hibernate/restore refusal paths, debugfs manager creation, and unload leak or use-after-free checks. Logs from capability printing, memory limits, shader model selection, DMA mode selection, and module version reporting are useful bring-up signals.
