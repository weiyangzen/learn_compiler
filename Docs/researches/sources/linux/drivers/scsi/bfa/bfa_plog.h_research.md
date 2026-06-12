# Research: sources/linux/drivers/scsi/bfa/bfa_plog.h

## Purpose
`bfa_plog.h` defines the fixed-size per-port logging buffer used by BFA components. It standardizes record layout, log type, module identifiers, event identifiers, signature, circular-buffer dimensions, and logging APIs for strings, integer arrays, Fibre Channel headers, and Fibre Channel headers with payload metadata.

## Important APIs/Data Structures
- `BFA_PL_NLOG_ENTS` fixes the log depth at 256 records.
- `BFA_PL_LOG_REC_INCR()` advances a circular-buffer index modulo the record count.
- `enum bfa_plog_log_type` distinguishes invalid, integer, and string records.
- `struct bfa_plog_rec_s` stores timestamp, source port, module id, event id, log type, integer count, misc field, and either a 32-byte string or eight 32-bit integers.
- `enum bfa_plog_mid` identifies logging modules such as driver, HAL, HAL FCXP, HAL UF, FCS, and LPS. Comments require append-only changes and matching user-facing strings.
- `enum bfa_plog_eid` identifies event types including IOC enable/disable, port enable/disable, port state change, Tx/Rx outcomes, CT in/out, driver start, RSCN, debug, FIP events, login/logout, and trunk state changes.
- `struct bfa_plog_s` contains signature, enable flag, ticks, head/tail indexes, and the record array.
- Public APIs are `bfa_plog_init()`, `bfa_plog_str()`, `bfa_plog_intarr()`, `bfa_plog_fchdr()`, and `bfa_plog_fchdr_and_pl()`.

## Control Flow
Users initialize a `struct bfa_plog_s` with `bfa_plog_init()`, then append records with one of the logging helpers. The circular-buffer macro indicates that record indexes wrap at `BFA_PL_NLOG_ENTS`, preserving fixed memory use. Log consumers can interpret `mid` and `eid` through stable enum values and inspect the union based on `log_type`.

## Dependencies
The header includes `bfa_fc.h` and `bfa_defs.h`. It depends on Fibre Channel header type `struct fchs_s`, BFA integer/status types, and any implementation that supplies timestamps and port/module/event metadata. It is embedded in the top-level BFA object via the `plog` pointer in `struct bfa_s` from `bfa_modules.h`.

## Integration Points
- `struct bfa_s` stores a `struct bfa_plog_s *plog`, making this log available to broader BFA modules.
- FC-specific logging helpers accept `struct fchs_s`, tying port log records to Fibre Channel frame headers and optional payload word logging.
- Module and event IDs create a compatibility contract with external BFAL/string-conversion tooling described by comments in the file.

## Risks
- The module and event enums must not be reordered or have entries removed, because external tooling maps numeric IDs to strings.
- String logs are capped at 32 bytes and integer logs at eight words; implementations must truncate or bound copies correctly.
- The record layout is fixed and may be read by tools; structure packing/alignment assumptions should be treated carefully.
- Circular-buffer head/tail updates need concurrency discipline in implementation code, which is not shown in this header.

## Test/Build Signals
Build validation should ensure all logging APIs match their implementations and that `struct fchs_s` is visible through `bfa_fc.h`. Runtime signals include correct initialization signature, enable/disable behavior, circular wrap at 256 records, accurate string/integer/FC-header record formatting, and stable decoding of module/event IDs by any associated diagnostic tooling.
