# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_ctl_drv.c

## Purpose
This file implements the `qat_adf_ctl` character device and its ioctl-based control plane. It imports userspace config linked lists into the in-kernel config store, starts and stops devices, reports device count and status, and bootstraps several global QAT subsystems during module init.

## Important APIs/Data Structures
Important structures are `adf_ctl_drv_info` and the packed config ABI structures imported from userspace. Key APIs are `adf_chr_drv_create()`, `adf_copy_key_value_data()`, the `adf_ctl_ioctl_*` handlers, and `adf_register_ctl_device_driver()`/`adf_unregister_ctl_device_driver()`.

## Control Flow
All ioctls are serialized by `adf_ctl_lock`. Config import walks userspace-provided linked lists, creates sections and key/value entries in the device config store, and marks the device configured. Stop/start/status/count ioctls delegate to the common device-manager and lifecycle helpers. Module init also brings up workqueues, AER, PF/VF helpers, and crypto/compression registration in a carefully unwound order.

## Dependencies
It depends on the common manager, config store, lifecycle runtime, crypto/compression registration hooks, and PF/VF/AER workqueue infrastructure.

## Integration Points
It is the main userspace-facing control path for the driver and also the bootstrap point for several shared subsystems the family modules rely on.

## Risks
The main risks are malformed userspace list traversal and the coupling between user control and subsystem bootstrap. Failure in bootstrap can make the control path unavailable even if the ioctl logic is otherwise correct.

## Test/Build Signals
Signals are device-node creation, ioctl return codes, init/unwind logs, and interaction with `adf_dev_up()`/`adf_dev_down()`. There are no self-tests.
