# Research: sources/linux/drivers/scsi/scsi_trace.c

## Purpose

`scsi_trace.c` formats SCSI command descriptor blocks for trace events. It parses common SCSI CDB opcodes and emits compact human-readable fields such as LBA, transfer length, protection bits, allocation length, zone ID, and service-action names.

## Important APIs/data structures

- Public formatter: `scsi_trace_parse_cdb(struct trace_seq *p, unsigned char *cdb, int len)`.
- Opcode-specific helpers: `scsi_trace_rw6()`, `scsi_trace_rw10()`, `scsi_trace_rw12()`, `scsi_trace_rw16()`, `scsi_trace_rw32()`, `scsi_trace_unmap()`, `scsi_trace_service_action_in()`, `scsi_trace_maintenance_in()`, `scsi_trace_maintenance_out()`, `scsi_trace_zbc_in()`, `scsi_trace_zbc_out()`, `scsi_trace_atomic_write16_out()`, `scsi_trace_varlen()`, and `scsi_trace_misc()`.
- Service-action helpers: `SERVICE_ACTION16(cdb)` and `SERVICE_ACTION32(cdb)`.

## Control flow

`scsi_trace_parse_cdb()` switches on `cdb[0]` and dispatches to the matching parser. Read/write parsers extract LBA and transfer length using unaligned big-endian helpers. Service-action commands perform a second switch on the service-action field and print a known command name or `UNKNOWN`. Unsupported opcodes return `-` through `scsi_trace_misc()`. Each parser writes to `trace_seq`, appends a NUL byte, and returns the buffer pointer captured before formatting.

## Dependencies

The file depends on trace sequence APIs, unaligned big-endian accessors, SCSI opcode constants, and trace event declarations from `<trace/events/scsi.h>`.

## Integration points

SCSI trace events can call `scsi_trace_parse_cdb()` to turn raw CDB bytes into structured text. The parser covers common block, service action, maintenance, zoned block command, variable-length, UNMAP, WRITE SAME, and WRITE ATOMIC command forms used by the SCSI I/O path.

## Risks

The parser assumes the CDB buffer is long enough for the selected opcode; the `len` parameter is accepted but not used for bounds checks. Trace-only code should not affect I/O behavior, but malformed or truncated trace input could read beyond the supplied CDB. Command coverage is partial, so unknown or newer service actions degrade to `UNKNOWN` or `-`.

## Test/build signals

Build requires SCSI trace event support and the relevant opcode definitions. Runtime validation is visible in SCSI trace output: READ/WRITE commands should show correct LBA and transfer lengths, service-action commands should show known names, and unsupported commands should emit the fallback marker.
