# Research: sources/linux/drivers/char/tpm/eventlog/tpm1.c
## Purpose
This file implements seqfile iteration and formatting for TPM 1.x firmware measurement logs. It supports both a raw binary export and a legacy ASCII interpretation of event records.

## Important APIs/Data Structures
- Exports `tpm1_ascii_b_measurements_seqops` and `tpm1_binary_b_measurements_seqops`.
- `tpm1_bios_measurements_start()`, `next()`, and `stop()` walk `struct tcpa_event` records inside `chip->log`.
- `get_event_name()` maps TPM 1.x event types and PC event IDs into human-readable labels.
- Uses eventlog structures such as `struct tcpa_event` and `struct tcpa_pc_event`.

## Control Flow
The seqfile iterator starts at `chip->log.bios_event_log`, validates each variable-length `struct tcpa_event`, and stops when it reaches an all-zero terminator or would exceed `bios_event_log_end`. The binary `show()` path endian-corrects the fixed header fields and emits the raw record bytes. The ASCII `show()` path prints PCR index, SHA-1 digest, event type, and a derived event name or payload summary.

## Dependencies
- Seqfile and securityfs usage from the surrounding eventlog layer.
- `do_endian_conversion()` and TPM eventlog record definitions from the TCG eventlog headers.
- Shared TPM chip state from `../tpm.h` and declarations from `common.h`.

## Integration Points
- Selected by `tpm_bios_log_setup()` in `common.c` for TPM1 chips.
- Reads only the `chip->log` buffer prepared by ACPI, OF, or other firmware readers.
- The ASCII representation is exposed as `ascii_bios_measurements`; the binary representation backs `binary_bios_measurements`.

## Risks
- Parsing trusts event sizes enough to step through a firmware-supplied blob; malformed logs can truncate the iterator or hide later entries.
- The ASCII formatter only understands a limited set of legacy event IDs and may emit empty or partial labels for vendor-specific events.
- Uses fixed assumptions such as 20-byte digests and legacy event layouts, so it is inappropriate for TPM2 crypto-agile logs.

## Test/Build Signals
- Built unconditionally into the core `tpm.o`.
- Successful runtime use is visible through readable `ascii_bios_measurements` and `binary_bios_measurements` securityfs files on TPM1 devices.
- Iterator guard conditions are the primary corruption-detection signals: invalid length or terminator patterns stop iteration rather than crashing.
