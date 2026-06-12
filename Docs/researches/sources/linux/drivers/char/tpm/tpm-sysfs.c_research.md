# Research: sources/linux/drivers/char/tpm/tpm-sysfs.c
## Purpose
This file defines the TPM sysfs attribute model. It exposes TPM1 state such as PCRs, PUBEK, enabled/owned/active flags, timeouts, and durations, and TPM2-oriented attributes such as version and optional null-key name, plus per-bank PCR directories for all allocated PCR banks.

## Important APIs/Data Structures
- TPM1 attribute show/store helpers such as `pubek_show()`, `pcrs_show()`, `enabled_show()`, `owned_show()`, and `cancel_store()`.
- `tpm_version_major_show()` and optional `null_name_show()` cover version-neutral and TPM2-HMAC-specific reporting.
- `struct tpm_pcr_attr` and the `PCR_ATTR_BUILD()` macro family generate per-PCR sysfs attributes for multiple hash banks.
- `tpm_sysfs_add_device()` populates `chip->groups[]` based on chip type and allocated banks.

## Control Flow
At registration time `tpm_sysfs_add_device()` chooses either the TPM1 or TPM2 top-level attribute group, then appends one PCR-bank group for each allocated bank in `chip->allocated_banks`. Individual attribute reads typically call `tpm_try_get_ops()`, issue TPM1 or generic PCR commands, format the results into text, and release chip ops. The macro-generated PCR bank attributes dispatch to `pcr_value_show()`, which performs a bank-specific `tpm_pcr_read()`.

## Dependencies
- Generic TPM command helpers from `tpm-interface.c`.
- TPM1 capability and PCR helpers from `tpm1-cmd.c`.
- Hash metadata such as `hash_digest_size` and TPM algorithm IDs via `tpm.h` and external kernel crypto definitions.

## Integration Points
- Called by `tpm_chip_register()` before the device is added to the system.
- Legacy parent-directory symlinks in `tpm-chip.c` reference the names created here.
- `null_name_show()` depends on the TPM2 authenticated-session initialization path in `tpm2-sessions.c`.

## Risks
- The generated PCR attribute sets assume 24 PCRs per bank; missing PCRs show up as runtime `-EINVAL` rather than absence of the file.
- TPM1 sysfs reads actively issue TPM commands, so slow or unavailable hardware surfaces as read latency or empty outputs.
- Unsupported bank algorithms are logged but not exported, which can hide PCR visibility on newer hardware until the switch statement is extended.

## Test/Build Signals
- Successful sysfs population is visible under `/sys/class/tpm/tpmX/` with both top-level attributes and `pcr-<hash>/` directories.
- Build coverage should include `CONFIG_TCG_TPM2_HMAC` both on and off because `null_name` is conditional.
- Runtime logs for unsupported bank algorithms are the main signal that `TPM_MAX_HASHES` or attribute-generation coverage is lagging hardware.
