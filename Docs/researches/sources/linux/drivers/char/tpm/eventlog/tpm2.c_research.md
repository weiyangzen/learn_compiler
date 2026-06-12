# Research: sources/linux/drivers/char/tpm/eventlog/tpm2.c
## Purpose
This file implements seqfile iteration for TPM 2.0 firmware event logs in the crypto-agile TCG format. It exposes only a binary view because TPM2 event records are more complex and firmware-standardized than the TPM1 ASCII path.

## Important APIs/Data Structures
- Exports `tpm2_binary_b_measurements_seqops`.
- `calc_tpm2_event_size()` wraps `__calc_tpm2_event_size()` to validate and size a `struct tcg_pcr_event2_head`.
- `tpm2_bios_measurements_start()`, `next()`, and `show()` drive seqfile traversal.
- Uses the initial `struct tcg_pcr_event` SpecID header plus subsequent `struct tcg_pcr_event2_head` entries.

## Control Flow
The iterator treats the first log entry specially: position zero returns `SEQ_START_TOKEN` for the SpecID event if it fits inside the log buffer and is nonzero. Later positions move past the initial header, then repeatedly compute each event size with `calc_tpm2_event_size()` and stop on invalid or out-of-bounds records. The `show()` callback writes either the initial header record or the current event bytes directly to the seqfile.

## Dependencies
- TPM eventlog helpers from `<linux/tpm_eventlog.h>`, especially `__calc_tpm2_event_size()`.
- Shared TPM state from `../tpm.h` and declarations from `common.h`.
- Seqfile infrastructure used by the common eventlog layer.

## Integration Points
- Chosen by `tpm_bios_log_setup()` in `common.c` when the firmware reader returns `EFI_TCG2_EVENT_LOG_FORMAT_TCG_2`.
- Consumes the raw log buffer prepared by `acpi.c`, `efi.c`, or `of.c`.
- Publishes the bytes through the shared `binary_bios_measurements` securityfs interface.

## Risks
- Correct traversal depends on the integrity of the initial SpecID header because later event sizing uses it to interpret crypto-agile records.
- The iterator uses strict bounds checks and will silently truncate on malformed entries rather than attempting partial recovery.
- There is no ASCII decoder here, so debugging malformed TPM2 logs requires external tools that understand the binary format.

## Test/Build Signals
- Built unconditionally into `tpm.o`.
- Runtime success is visible through readable TPM2 `binary_bios_measurements` output.
- The main corruption signal is `calc_tpm2_event_size()` returning zero or an event range exceeding `bios_event_log_end`, which stops iteration.
