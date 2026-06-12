# Research: sources/linux/drivers/char/tpm/tpm_atmel.c
## Purpose
This file implements a legacy Atmel TPM 1.1 backend. It discovers the device through legacy I/O port registers, exposes simple byte-oriented send/receive/status operations, and registers the device as a platform TPM using the generic TPM core.

## Important APIs/Data Structures
- `struct tpm_atmel_priv` stores the mapped I/O base, region ownership, and size.
- `atmel_verify_tpm11()` and `atmel_get_base_addr()` discover and validate the device.
- `tpm_atml_send()`, `tpm_atml_recv()`, `tpm_atml_status()`, and `tpm_atml_cancel()` implement `tpm_class_ops`.
- `init_atmel()` and `cleanup_atmel()` register the platform device/driver and TPM chip.

## Control Flow
Module init registers a platform driver, probes legacy Atmel identification registers, maps the device I/O port window, claims the region if possible, registers a synthetic `platform_device`, allocates private state, allocates a `tpm_chip`, and finally registers it through `tpm_chip_register()`. Runtime command transmission is simple: bytes are written directly to the I/O data register, response bytes are read back while checking status bits, and cancellation writes an abort bit to the status register. Module exit unregisters the TPM chip, releases the I/O region, and removes the synthetic platform device.

## Dependencies
- Generic TPM core from `tpm.h`.
- Legacy x86-style port I/O helpers, resource claiming, and platform-device infrastructure.
- Generic PM callbacks `tpm_pm_suspend()` and `tpm_pm_resume()`.

## Integration Points
- Uses `tpmm_chip_alloc()` and `tpm_chip_register()` like newer backends, despite legacy discovery.
- Exposes a TPM1 backend to the common userspace, sysfs, and eventlog layers.

## Risks
- The discovery path is highly platform-specific and assumes legacy index/data I/O access patterns and a TPM 1.1 signature.
- Response parsing is byte-oriented and minimally defensive; if status bits lie, the receive path can mis-handle partial or malformed responses.
- The platform device is synthetic and global (`pdev` static), so the driver is effectively single-instance.

## Test/Build Signals
- Built only when `CONFIG_TCG_ATMEL` is enabled.
- Successful init requires the legacy Atmel signature and base-address discovery to work.
- Errors about header/data reads or stuck `DATA_AVAIL` are the main runtime diagnostics.
