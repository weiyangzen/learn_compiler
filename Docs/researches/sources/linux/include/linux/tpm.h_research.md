# Research: sources/linux/include/linux/tpm.h

## Purpose
This header defines the in-kernel Trusted Platform Module core interface: chip state, command buffers, TPM 1.2/2.0 constants, PCR access helpers, random-number access, and optional TPM2 HMAC session plumbing.

## Important APIs/data structures
- `struct tpm_chip` is the central TPM device object, embedding device/cdev nodes, operation locking, locality, flags, PCR bank metadata, event-log hooks, hwrng state, and optional HMAC auth state.
- `struct tpm_class_ops` is the low-level driver contract for send/receive/status/cancel/locality/clock operations.
- `struct tpm_buf`, `struct tpm_header`, `struct tpm_digest`, `struct tpm_bank_info`, `struct tpm_space`, and `struct tpm_bios_log` model command buffers, wire headers, PCR digests, context storage, and event logs.
- Public helpers include `tpm_buf_*()`, `tpm_transmit_cmd()`, `tpm_pcr_read()`, `tpm_pcr_extend()`, `tpm_get_random()`, `tpm_default_chip()`, and TPM2 auth/HMAC helpers.

## Control flow
TPM bus drivers populate `struct tpm_chip` and `struct tpm_class_ops`; TPM core code serializes access with `ops_sem` and `tpm_mutex`, formats commands in `struct tpm_buf`, appends handles/auth data, transmits via the class ops, then parses responses. PCR, random, and HMAC helpers are compiled as real declarations when TPM support is enabled and become conservative inline stubs when it is not.

## Dependencies
The header depends on kernel device, cdev, filesystem, ACPI, highmem, hwrng, crypto hash/AES metadata, unaligned helpers, and TPM-related Kconfig options such as `CONFIG_TCG_TPM`, `CONFIG_ACPI`, and `CONFIG_TCG_TPM2_HMAC`.

## Integration points
It integrates with TPM bus drivers, key/trusted-key code, the hwrng framework, sysfs/securityfs event-log consumers, ACPI locality handling, PCR measurement users, and TPM2 authenticated command paths.

## Risks
Incorrect buffer sizing or endian handling can corrupt TPM command streams. Stubbed builds return `-ENODEV` or `NULL`, so callers must handle TPM absence. HMAC session helpers have strict ordering expectations, and chip flags change security-sensitive behavior such as firmware-upgrade mode, null-key handling, and disabled state.

## Test/build signals
Build coverage should include TPM enabled, TPM disabled, ACPI enabled, and TPM2 HMAC enabled/disabled. Runtime signals include successful chip registration, PCR read/extend, random reads, event-log exposure, locality transitions, and authenticated command validation.
