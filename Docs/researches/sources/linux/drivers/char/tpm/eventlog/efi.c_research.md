# Research: sources/linux/drivers/char/tpm/eventlog/efi.c
## Purpose
This file reads a TPM2 event log from EFI configuration tables. It supports both the main EFI log and the "final events" log, combining them when both are present.

## Important APIs/Data Structures
- `tpm_read_log_efi()` is the exported reader used by the common eventlog layer.
- Uses `struct linux_efi_tpm_eventlog` and `struct efi_tcg2_final_events_table` from EFI/TCG headers.
- Writes into `struct tpm_bios_log` via `chip->log`.
- Relies on global EFI state such as `efi.tpm_log`, `efi.tpm_final_log`, and `efi_tpm_final_log_size`.

## Control Flow
The function rejects non-TPM2 chips and invalid EFI table addresses up front. It first maps the fixed-size EFI log header to discover the payload length, remaps the full header plus payload, duplicates the main log into device-managed memory, and records the log version. If a final-events table is also available and the log version is TCG 2.0, it maps that table, subtracts the preboot overlap size, reallocates the existing buffer, and appends the post-ExitBootServices events onto the main log.

## Dependencies
- EFI services via `<linux/efi.h>` and `memremap()/memunmap()`.
- TPM eventlog definitions from `<linux/tpm_eventlog.h>`.
- Shared TPM state from `../tpm.h` and eventlog declarations from `common.h`.

## Integration Points
- Invoked by `tpm_read_log()` in `common.c` if ACPI did not return a usable log.
- Produces a single combined raw byte stream for the TPM2 binary seqfile reader in `tpm2.c`.
- Uses devm allocation so cleanup follows the TPM device lifetime without a custom free hook.

## Risks
- EFI table sizes are trusted enough to drive remapping and append sizing; malformed firmware tables can still lead to allocation or validation failures.
- The function appends the final log without deduplicating events beyond skipping the firmware-reported preboot prefix, so firmware overlap bugs could still duplicate entries.
- TPM1 chips always return `-ENODEV`, so mixed-firmware systems depend on the ACPI or OF paths for legacy logs.

## Test/Build Signals
- Compiled only when `CONFIG_EFI` adds `eventlog/efi.o`.
- Runtime signals include kernel errors for failed table mapping and warnings for empty EFI log areas.
- A successful return hands back the EFI log version, which drives TPM2 binary export in `common.c`.
