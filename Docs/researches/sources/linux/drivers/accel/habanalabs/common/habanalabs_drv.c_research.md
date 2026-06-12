# Research: sources/linux/drivers/accel/habanalabs/common/habanalabs_drv.c

## Purpose
This file is the top-level common driver entry point for Habanalabs accelerators. It binds the PCI driver, exposes the DRM compute interface, creates and destroys `struct hl_device` instances, applies module parameter driven policy, and bridges probe/remove/reset/power-management events into the larger device lifecycle implemented elsewhere.

## Important APIs and data structures
`static const struct drm_ioctl_desc hl_drm_ioctls[]` defines the compute-facing ioctl surface for info, command buffers, command submission, waits, memory, and debug operations.

`static const struct file_operations hl_fops` and `static const struct drm_driver hl_driver` bind generic DRM open/release/ioctl/mmap hooks to Habanalabs-specific open and close paths.

`static DEFINE_IDR(hl_devs_idr)` plus `hl_devs_idr_lock` track device instances by minor/control-device id for the char-device control path.

`get_asic_type`, `is_asic_secured`, `copy_kernel_module_params_to_device`, `set_driver_behavior_per_device`, and `fixup_device_params` derive per-device policy from PCI IDs and module parameters such as `timeout_locked`, `reset_on_lockup`, `memory_scrub`, and `boot_error_status_mask`.

`hl_device_open` allocates `struct hl_fpriv`, initializes per-open context/memory managers, checks device state gates, creates the compute context, and attaches file-private state.

`hl_device_open_ctrl` is the separate control-device open path, with a narrower file-private setup and its own list membership.

`hl_pci_probe`, `hl_pci_remove`, `hl_pci_err_detected`, `hl_pci_err_resume`, `hl_pci_err_slot_reset`, `hl_pci_reset_prepare`, and `hl_pci_reset_done` are the PCI lifecycle and recovery hooks.

## Control flow
Module load starts in `hl_init`, which allocates a major range and registers the PCI driver. PCI discovery enters `hl_pci_probe`, which calls `create_hdev`, stores the device in PCI drvdata, and then delegates the heavy initialization to `hl_device_init`.

`create_hdev` allocates the DRM-backed `struct hl_device`, identifies the ASIC, copies module parameters, applies common defaults and ASIC-specific fixups, and allocates an internal device id from `hl_devs_idr`.

User compute opens enter `hl_device_open`. The function builds `hpriv`, initializes the context manager and mmap buffer manager, checks multiple state gates (`hl_device_operational`, DRAM scrub, compute context exclusivity), creates the compute context with `hl_ctx_create`, links the open into `hdev->fpriv_list`, enables activity reporting, and exposes debugfs state.

Control opens enter `hl_device_open_ctrl`, resolve the device through `hl_devs_idr`, and add the open into `hdev->fpriv_ctrl_list` only if the control device is operational.

Device removal is symmetric: `hl_pci_remove` calls `hl_device_fini`, clears drvdata, and removes the device id via `destroy_hdev`.

Error handling is layered. PCI AER callbacks halt engines, request reset/recovery, mark the device disabled during reset preparation, and trigger a hard device reset after FLR-like reset completion.

## Dependencies
This file depends on the shared Habanalabs core definitions from `habanalabs.h`, on PCI and DRM subsystems, and on device-specific callbacks exposed through `hdev->asic_funcs`.

It assumes lifecycle helpers such as `hl_device_init`, `hl_device_fini`, `hl_device_suspend`, `hl_device_resume`, `hl_device_reset`, `hl_ctx_create`, `hl_device_release`, `hl_mmap`, and debugfs/error-capture helpers are implemented in other source files.

The ASIC classification path relies on PCI ID constants and revision values from the included PCI hardware headers.

## Integration points
This file is the integration seam between kernel subsystems and the rest of the driver: PCI probe/remove and AER feed into `hl_device_*` lifecycle code, DRM file opens feed into per-process context creation, and the exported ioctl table hands memory/debug/submit/info requests to their dedicated implementation files.

The `hl_driver` object ties the compute device path to DRM, while `hl_ioctl_control` is reached indirectly through the control-device char node opened by `hl_device_open_ctrl`.

## Risks
The driver enforces compute-context exclusivity with several state checks in `hl_device_open`; regressions here would surface as spurious `-EAGAIN`, `-EPERM`, or `-EBUSY` failures on user opens.

`fixup_device_params` encodes policy that changes behavior substantially per ASIC and per module parameter. A wrong timeout or reset policy would shift error recovery characteristics for the whole device.

`destroy_hdev` only removes the idr entry; it assumes the deeper device teardown already happened. Misordered callers could leave reachable but half-destroyed state.

The PCI reset-done path always triggers a hard reset request with bypass-to-FW flags, so changes here are high risk for recovery flows after FLR or bus errors.

## Test and build signals
Build signals are explicit in this file: it is the compilation unit providing `module_init`/`module_exit`, PCI ID tables, DRM ioctl registration, and module parameters.

Runtime signals worth watching are successful probe logs, open failures gated by device status strings, and PCI error/reset logs such as "PCI frozen state error detected", "PCI slot reset detected", and "Resuming device after PCI slot reset".

Because the file is mostly lifecycle glue, validation should focus on probe/open/remove/recovery scenarios rather than isolated unit behavior.
