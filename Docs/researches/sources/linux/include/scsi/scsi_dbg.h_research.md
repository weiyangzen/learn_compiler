# Research: sources/linux/include/scsi/scsi_dbg.h

## Purpose
`scsi_dbg.h` declares SCSI debug and formatting helpers for commands, sense data, result codes, opcode names, and host-byte strings.

## Important APIs/Data Structures
- Command helpers: `scsi_print_command()` and `__scsi_format_command()`.
- Sense helpers: `scsi_print_sense_hdr()`, `scsi_print_sense()`, and `__scsi_print_sense()`.
- Result helper: `scsi_print_result()`.
- Optional constant-string helpers under `CONFIG_SCSI_CONSTANTS`: `scsi_opcode_sa_name()`, `scsi_sense_key_string()`, `scsi_extd_sense_format()`, `scsi_mlreturn_string()`, and `scsi_hostbyte_string()`.

## Control Flow
Callers invoke print/format helpers from error, tracing, or diagnostic paths. When `CONFIG_SCSI_CONSTANTS` is disabled, inline fallbacks return `NULL` for most string lookups while preserving limited service-action behavior for opcodes that carry service actions.

## Dependencies
The header forward-declares SCSI command, device, and sense types and relies on opcode constants from included SCSI protocol headers through callers.

## Integration Points
It integrates with SCSI EH logs, low-level driver diagnostics, command tracing, and user-visible kernel messages. The optional constants setting controls whether symbolic strings are available.

## Risks
Debug formatting should not be used as a functional dependency because many helpers degrade to `NULL` without `CONFIG_SCSI_CONSTANTS`. Logging raw command/sense data must avoid assuming CDB lengths beyond what the caller supplies.

## Test/Build Signals
Build signals should cover configurations with and without `CONFIG_SCSI_CONSTANTS`. Runtime signals include useful command and sense logs during SCSI failures and correct fallback behavior when symbolic constants are omitted.
