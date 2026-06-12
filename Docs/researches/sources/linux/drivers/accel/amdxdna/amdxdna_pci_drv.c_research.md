# Research: sources/linux/drivers/accel/amdxdna/amdxdna_pci_drv.c

## Purpose
- Implements the generic AMD XDNA PCI DRM driver shell: PCI ID matching, client open or close handling, ioctl registration, probe/remove sequencing, and PM-op registration.

## Important APIs/Data Structures
- Lifecycle: `amdxdna_probe()`, `amdxdna_remove()`, `amdxdna_drm_open()`, `amdxdna_drm_close()`.
- Query or state dispatch: `amdxdna_drm_get_info_ioctl()`, `amdxdna_drm_get_array_ioctl()`, `amdxdna_drm_set_state_ioctl()`.
- Driver tables: `pci_ids`, `amdxdna_ids`, `amdxdna_drm_ioctls`, `amdxdna_drm_drv`, and `amdxdna_pm_ops`.
- Main state: `struct amdxdna_dev`, `struct amdxdna_client`, per-client SVA/PASID fields, workqueue, and `client_list`.

## Control Flow
- Probe allocates the DRM device wrapper, resolves the device revision to an `amdxdna_dev_info`, initializes locking and notifier infrastructure, initializes the IOMMU mode, creates the notifier workqueue, calls the device-specific `ops->init`, adds sysfs attributes, and finally registers the DRM device.
- Open allocates a client object, optionally binds SVA and retrieves a PASID when force-IOVA is not active, initializes SRCU and xarray state, then links the client into `xdna->client_list`.
- Close and remove both route through `amdxdna_client_cleanup()`, which tears down contexts, heap BOs, SRCU, SVA bindings, and process-mm references.
- IOCTL handlers are intentionally thin and delegate device-specific work through the `dev_info->ops` table while holding `dev_lock` where required.

## Dependencies
- Depends on the device-specific backend supplied by the NPU register-table files and `aie2_pci.c`.
- Uses `amdxdna_ctx.c`, `amdxdna_gem.c`, `amdxdna_pm.c`, `amdxdna_sysfs.c`, and `amdxdna_iommu.c`.

## Integration Points
- This is the main join point between PCI enumeration and the AMD XDNA execution or memory-management subsystems.
- Runtime PM hooks registered here call into the generic PM wrapper in `amdxdna_pm.c`, which in turn delegates to device-specific suspend or resume logic.

## Risks
- Client teardown touches contexts, BOs, SVA bindings, and mm references; ordering mistakes would cause leaks or use-after-free bugs.
- Device revision matching is strict; unsupported revisions quietly fail probe even if the vendor or device ID matches.

## Test/Build Signals
- Build signals: DRM ioctl table registration, PCI driver registration, and successful linkage of all backend ops.
- Runtime signals: clean probe on supported revisions, valid client open with PASID or SVA where expected, and orderly removal with no remaining clients.
