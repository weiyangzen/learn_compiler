# Research: sources/linux/drivers/char/tpm/eventlog/acpi.c
## Purpose
This file reads the firmware event log from ACPI tables and memory mappings, then stores the raw log into `chip->log` for later export through securityfs. It handles both legacy TCPA-style TPM 1.x logs and TPM2 logs described by the ACPI `TPM2` table.

## Important APIs/Data Structures
- `struct acpi_tcpa` models the legacy `TCPA` table layout for client and server platform classes.
- `tpm_read_log_acpi()` is the exported entry point used by the common eventlog setup code.
- `tpm_is_tpm2_log()` validates that a mapped TPM2 log begins with a `TCG_EfiSpecIDEvent` signature.
- `tpm_bios_log_free()` is a `devm_add_action()` callback that frees the copied log buffer.
- Uses `struct tpm_bios_log` embedded in `struct tpm_chip` via `chip->log`.

## Control Flow
`tpm_read_log_acpi()` first rejects chips without an ACPI handle. For TPM2 chips it reads the `TPM2` ACPI table, extracts the physical log address and minimum length from the physical interface extension, and tags the result as TCG 2.0 format. For TPM 1.x it reads the `TCPA` table, chooses client or server fields based on `platform_class`, and tags the result as TCG 1.2 format. It then allocates a kernel buffer, maps the firmware memory range with `acpi_os_map_iomem()`, copies the log, optionally validates the TPM2 header, and registers a devm cleanup action.

## Dependencies
- ACPI core helpers such as `acpi_get_table()`, `acpi_put_table()`, and `acpi_os_map_iomem()`.
- TPM eventlog structures from `<linux/tpm_eventlog.h>`.
- Shared TPM driver state from `../tpm.h` and eventlog declarations from `common.h`.

## Integration Points
- Called by `tpm_read_log()` in `eventlog/common.c` before EFI and OF fallbacks.
- Populates `chip->log.bios_event_log` and `chip->log.bios_event_log_end`, which are later consumed by the TPM1 or TPM2 seqfile readers.
- Uses `TPM_CHIP_FLAG_TPM2` to select the ACPI table format and validation logic.

## Risks
- ACPI does not associate logs with a specific TPM instance, so multiple ACPI TPM devices may see the same log.
- Bad firmware lengths or addresses can cause empty-log or mapping failures; the code converts many of these to `-ENODEV` so another reader can try.
- TPM2 validation is intentionally shallow: it only checks for the SpecID signature, not full structural integrity of the entire log.

## Test/Build Signals
- Compiled only when `CONFIG_ACPI` pulls `eventlog/acpi.o` into `tpm.o`.
- Runtime success is signaled by a nonnegative format return and subsequent creation of `binary_bios_measurements`.
- Warning paths such as `TCPA log area empty` or `Failed to map ACPI memory` are the main operational diagnostics.
