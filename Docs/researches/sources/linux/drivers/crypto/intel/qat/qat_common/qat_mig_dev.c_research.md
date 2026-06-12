# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_mig_dev.c

## Purpose
This file provides the exported migration-device wrapper for QAT virtual-function migration support. It validates that a parent accelerator exposes a complete migration-ops table and forwards each migration lifecycle call to those device-specific operations.

## Important APIs / Data Structures
- `qat_vfmig_create()` resolves a `pci_dev` to `adf_accel_dev`, validates `struct qat_migdev_ops`, and allocates `struct qat_mig_dev`.
- Forwarders include `qat_vfmig_init()`, `cleanup()`, `reset()`, `open()`, `close()`, `suspend()`, `resume()`, `save_state()`, `save_setup()`, `load_state()`, and `load_setup()`.
- `qat_vfmig_destroy()` frees the wrapper object.

## Control Flow
Creation is the only function with substantive logic: it looks up the parent accelerator, verifies every required migration callback is present, then allocates and initializes the wrapper with `vf_id` and `parent_accel_dev`. All other functions read the stored parent device and dispatch directly through `GET_VFMIG_OPS(accel_dev)`. Destruction simply frees the wrapper.

## Dependencies
- QAT core device manager helpers from `adf_common_drv.h`.
- Public migration types from `<linux/qat/qat_mig_dev.h>`.
- A device-specific `qat_migdev_ops` table attached to the accelerator.

## Integration Points
- Exported GPL symbols make this the stable adapter used by external QAT migration users.
- Ties PCI VF identity to the per-accelerator migration implementation.

## Risks
- The wrapper assumes `mdev` is valid after creation; there is no defensive null checking in forwarders.
- Missing or partially populated migration ops cause creation-time rejection, so device-specific initialization must be complete before use.

## Test / Build Signals
- Exported-symbol file rather than a module entry point.
- Good validation includes creation against both supported and unsupported devices and exercising each forwarded lifecycle method through a mock or real VF migration flow.
