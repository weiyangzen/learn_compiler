# Research: sources/linux/drivers/firmware/efi/tpm.c

## Purpose
Reserves EFI TPM event-log tables during early boot and computes the size of the TPM 2.0 final events log.

## Important APIs/data structures
Exports `efi_tpm_final_log_size`. `efi_tpm_eventlog_init()` handles `linux_efi_tpm_eventlog` and `efi_tcg2_final_events_table`. `tpm2_calc_event_log_size()` iterates TPM2 event records using `__calc_tpm2_event_size()`.

## Control flow
If no base TPM log exists, init exits. Otherwise it early-maps the log header, reserves its memory, optionally maps the final-events table, validates TPM2 format, parses final events, reserves that memory, records final-log size, and unmaps headers.

## Dependencies
Uses EFI table addresses, early ioremap, memblock reservation, TPM event-log parsing helpers, and init-time memory APIs.

## Integration points
Feeds later TPM event-log readers by preserving firmware-provided log memory and exporting final event-log size.

## Risks
Invalid firmware table sizes or malformed TPM2 events can cause parse failures. The final event parser depends on the first log's algorithm-size information.

## Test/build signals
Boot logs should show either final-events absence, firmware-bug warnings, or successful reservation. TPM event-log exposure after boot is the functional signal.
