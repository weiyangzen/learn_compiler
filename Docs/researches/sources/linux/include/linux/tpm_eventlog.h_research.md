# Research: sources/linux/include/linux/tpm_eventlog.h

## Purpose
This header defines TPM event-log record formats and parser helpers for legacy TCPA logs, TCG EFI spec ID records, and TPM 2.0 event-log walking.

## Important APIs/data structures
- `struct tcpa_event`, `struct tcpa_pc_event`, `struct tcg_pcr_event`, `struct tcg_pcr_event2_head`, and `struct tcg_event_field` model event-log record layouts.
- `struct tcg_efi_specid_event_head`, `struct tcg_efi_specid_event_algs`, `struct tcg_algorithm_size`, and `struct tcg_algorithm_info` describe EFI TCG algorithm metadata.
- Enums such as `bios_platform_class`, `tcpa_event_types`, and `tcpa_pc_event_ids` classify platform and event types.
- Inline helpers validate, map, unmap, and advance through TPM 2.0 log entries while accounting for digest counts and event-field sizes.

## Control flow
Event-log consumers map a candidate record, validate digest and event sizes, convert endian-sensitive fields when needed, derive active hash algorithms from the Spec ID event, and advance to the next record. Parsing stops on malformed lengths, zero digests where disallowed, missing mapping, or exhausted buffer size.

## Dependencies
The header includes `linux/tpm.h` for digest structures and TPM algorithm constants. It also relies on mapping/unmapping macros supplied by the including event-log implementation and on endian conversion helpers.

## Integration points
It connects TPM chip event-log storage to firmware/EFI log parsers, binary and ASCII log seq_file views, PCR replay/measurement consumers, and platform integrity tooling.

## Risks
Event logs are firmware-provided byte streams, so length arithmetic, endian conversion, and flexible-array access are high-risk. Malformed digest counts or event sizes can desynchronize parsing. Different firmware log formats require careful Spec ID detection.

## Test/build signals
Useful signals include building TPM event-log code on EFI and non-EFI platforms, parsing known TCPA and TCG2 logs, rejecting truncated/malformed records, and exposing stable binary/ascii event-log output.
