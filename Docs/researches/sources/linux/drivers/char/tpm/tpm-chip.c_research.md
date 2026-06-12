# Research: sources/linux/drivers/char/tpm/tpm-chip.c
## Purpose
This file owns TPM chip lifetime and registration management. It allocates `struct tpm_chip`, exposes device references safely to callers, registers character devices and sysfs state, initializes hwrng and eventlog support, and handles orderly shutdown/unregistration.

## Important APIs/Data Structures
- Global objects `dev_nums_idr`, `tpm_class`, `tpmrm_class`, and `tpm_devt` define the TPM device namespace.
- `tpm_chip_alloc()` / `tpmm_chip_alloc()` allocate TPM chip instances and assign device numbers.
- `tpm_try_get_ops()` / `tpm_put_ops()` serialize access to active chip operations.
- `tpm_chip_bootstrap()`, `tpm_chip_register()`, and `tpm_chip_unregister()` implement the main device lifecycle.
- `tpm_devs_add()` / `tpm_devs_remove()` from `tpm2-space.c` are called here for TPM2 resource-manager nodes.

## Control Flow
Allocation initializes locks, class metadata, device numbering, cdev state, and a default TPM2 work space. Registration bootstraps the chip by powering it up, running auto-startup, and discovering PCR allocation. It then adds sysfs groups, firmware eventlog export, ACPI PPI links, hardware RNG support, the main char device, optional TPM2 resource-manager device, and legacy sysfs symlinks. Unregistration tears those down in reverse order and finally nulls out `chip->ops` under `ops_sem` so no new hardware calls can start. `tpm_try_get_ops()` wraps all normal command paths by pinning the device, taking the ops semaphore, locking `tpm_mutex`, rejecting suspended/disabled chips, and calling `tpm_chip_start()`.

## Dependencies
- Device model, IDR management, cdev APIs, hw_random, security/eventlog helpers, and the broader TPM protocol layer in `tpm.h`.
- ACPI PPI support when available.
- TPM1 or TPM2 PCR allocation logic via `tpm_get_pcr_allocation()`.

## Integration Points
- Central coordinator for almost every other file in this subset.
- Calls into `tpm-interface.c` for startup/command semantics, `tpm-sysfs.c` for attribute groups, `eventlog/common.c` for firmware logs, and `tpm2-space.c` for `tpmrm` devices.
- Backend drivers such as `st33zp24.c`, `tpm_atmel.c`, and `tpm_crb.c` all end their probe path in `tpm_chip_register()`.

## Risks
- The interplay between `ops_sem`, `tpm_mutex`, and device references is subtle; mistakes here would create use-after-free or unregister races across every backend.
- `tpm_chip_bootstrap()` marks the chip bootstrapped even on failure, intentionally preventing retries; that means transient startup failures can permanently suppress later initialization attempts.
- Legacy sysfs links and dual-device registration (`tpm` plus `tpmrm`) add teardown complexity and require strict reverse-order cleanup.

## Test/Build Signals
- Successful `tpm_chip_register()` is the strongest subsystem-level runtime signal.
- Diagnostics around `cdev_device_add()`, hwrng registration, and missing device numbers are direct build/runtime failure signals.
- Since `tpm_class_shutdown()` issues a TPM2 shutdown if possible, clean poweroff behavior is another integration signal for TPM2 backends.
