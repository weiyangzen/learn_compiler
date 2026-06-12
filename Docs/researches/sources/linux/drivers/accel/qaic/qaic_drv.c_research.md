# Research: sources/linux/drivers/accel/qaic/qaic_drv.c

## Purpose
Acts as the QAIC top-level driver: PCI probe/remove, DRM device creation, MHI controller bootstrap, user open/close handling, reset/power-management orchestration, and registration of auxiliary QAIC MHI services.

## Important APIs/Data Structures
`struct qaic_device_config` captures family/BAR layout differences for AIC080/AIC100/AIC200. The DRM entry points are `qaic_open()` and `qaic_postclose()`. Device lifecycle helpers include `create_qdev()`, `init_pci()`, `init_msi()`, `qaic_pci_probe()`, `qaic_pci_remove()`, `qaic_notify_reset()`, and `qaic_dev_reset_clean_local_state()`. The file also owns the QAIC-specific `drm_driver`, `pci_driver`, and `mhi_driver`.

## Control Flow
PCI probe allocates `qaic_device` and `qaic_drm_device`, maps BARs, sets up MSI/DBCs, registers the DRM device, and creates the QAIC MHI controller. The separate `QAIC_CONTROL` MHI probe is the point where firmware is considered booted; it opens the control channel, verifies protocol version, flips the device state to `QAIC_ONLINE`, and emits an online uevent. User open allocates a `qaic_user`, inserts it into the DRM device user list, and ties later ioctls to that context. Reset and suspend paths mark the device offline, wake all blocked waiters, flush data/control state, and coordinate MHI reset sequencing.

## Dependencies
Depends on DRM accel/GEM/ioctl infrastructure, PCI, MSI, workqueues, SRCU, MHI controller helpers, and all QAIC submodules: control, data, debugfs, RAS, SSR, timesync, and Sahara.

## Integration Points
This file is the root integrator for the entire QAIC stack. It registers the ioctls implemented in `qaic_control.c` and `qaic_data.c`, initializes sysfs/debugfs hooks, starts auxiliary MHI drivers (`sahara`, timesync, bootlog, RAS, SSR), and propagates reset/PM transitions into those subsystems via cleanup helpers.

## Risks
State transitions span PCI, MHI, DRM, SRCU, and per-user/per-DBC structures. Bringing the DRM device up before firmware is usable would expose dead endpoints, while tearing it down too early would race active files. Suspend/reset paths intentionally wake callers and null out ownership, so missing synchronization would manifest as use-after-free, stuck SRCU waiters, or DBC/resource leaks.

## Test/Build Signals
Successful build requires the whole QAIC object set plus external `mhi_controller` support. Runtime signals include PCI probe success, valid control protocol version `(5.x <= 5.0)`, online/offline uevents, successful auxiliary driver registration, and clean recovery through reset or system suspend/resume. Module parameter `datapath_polling` changes DBC completion behavior.
