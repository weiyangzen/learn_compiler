# Research: sources/linux/drivers/char/tpm/tpm2-cmd.c
## Purpose
This file implements TPM 2.0 protocol helpers used internally by the Linux TPM subsystem. It covers timeout defaults, command-duration mapping, PCR reads and extends, RNG access, capability/property discovery, context flushing, startup/self-test sequencing, command-attribute discovery, and PCR bank allocation.

## Important APIs/Data Structures
- `tpm2_find_hash_alg()` maps kernel crypto hash IDs to TPM algorithm IDs.
- `tpm2_pcr_read()`, `tpm2_pcr_extend()`, and `tpm2_get_random()` are core TPM2 data-path helpers.
- `tpm2_get_tpm_pt()`, `tpm2_get_cc_attrs_tbl()`, and `tpm2_find_cc()` discover TPM capabilities and command metadata.
- `tpm2_probe()`, `tpm2_auto_startup()`, and `tpm2_shutdown()` drive TPM2 lifecycle.
- `tpm2_get_pcr_allocation()` parses `TPM2_CAP_PCRS` and populates `chip->allocated_banks`.

## Control Flow
Helper functions marshal TPM2 commands with `tpm_buf`, transmit them through the generic interface, then parse TPM2-specific response layouts. Startup sets fixed timeout values, runs self-test, issues `TPM2_Startup` if the TPM reports `TPM2_RC_INITIALIZE`, fetches the command-attribute table, and then initializes optional authenticated sessions. Command-attribute discovery powers later handle counting in TPM2 space/session code. PCR allocation reads all available bank selections, filters to allocated banks, and fills digest sizes either from a static map or by probing a PCR read.

## Dependencies
- Generic TPM transmit and locking helpers from `tpm-interface.c`.
- Buffer helpers from `tpm-buf.c`.
- Optional session helpers from `tpm2-sessions.c` when integrity protection is enabled for commands like PCR extend and get-random.
- Hash metadata from the crypto layer.

## Integration Points
- Called by `tpm-interface.c`, `tpm-chip.c`, `tpm-sysfs.c`, and `tpm2-space.c`.
- Feeds TPM2 command metadata to session HMAC calculation and space virtualization.
- Startup path sets `TPM_CHIP_FLAG_FIRMWARE_UPGRADE` for field-upgrade or field-failure TPM states, which changes behavior in registration and sysfs.

## Risks
- Command-attribute table parsing is foundational: if it is wrong, TPM2 handle counting, session hashing, and resource-manager remapping all become unreliable.
- Startup intentionally tolerates some firmware-upgrade/failure modes by converting them to a registered-but-limited device; that can hide deeper hardware issues behind a softer failure mode.
- `disable_pcr_integrity` is a module parameter that trades bus security for compatibility/performance, affecting threat posture.

## Test/Build Signals
- Built unconditionally into `tpm.o`, with optional runtime behavior keyed off `CONFIG_TCG_TPM2_HMAC`.
- Runtime signals include successful command-attribute enumeration, populated PCR bank info, and optional `TPM_CHIP_FLAG_FIRMWARE_UPGRADE` transitions.
- `tpm2_find_cc()` and command-attribute table integrity are critical integration checks for TPM2 resource-manager and session code.
