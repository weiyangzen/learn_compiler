# Research: sources/linux/drivers/scsi/sense_codes.h

## Purpose

This header is a canonical table of T10 Additional Sense Code and Additional Sense Code Qualifier values. It is designed to be included by code that defines the `SENSE_CODE(code, text)` macro, allowing the same table to generate lookup data or switch entries elsewhere in the SCSI subsystem.

## Important APIs/data structures

- The only interface is repeated `SENSE_CODE(0xAABB, "description")` invocations, where the high byte is ASC and the low byte is ASCQ.
- The entries cover generic SCSI status explanations, protection-information failures, zoned block conditions, enclosure warnings, security errors, power conditions, copy/offload errors, and many device/media-specific cases.
- The table comment identifies the T10 ASC numeric list as the upstream source and notes the snapshot date used by this copy.

## Control flow

There is no control flow in this file. It is macro data. The including file controls what each `SENSE_CODE` invocation expands into and can therefore build arrays, case labels, or string mappings.

## Dependencies

The header depends entirely on an includer-provided `SENSE_CODE` macro. It intentionally has no include guard in the conventional sense because it may be included in macro-generation contexts.

## Integration points

The SCSI diagnostic and sense-printing code can use this table to convert ASC/ASCQ values into human-readable messages. Files in this work item, such as `sd.c`, `sd_zbc.c`, and `ses.c`, produce and print sense headers through SCSI helpers; those helpers are the likely consumers of this table.

## Risks

The table is data-heavy and must remain synchronized with T10 definitions. Duplicate, obsolete, or wildcard-style comments must be handled carefully by includers. Because the header is macro-expanded, syntax errors in any entry break every generated consumer. Changing strings can affect logs and tests that match diagnostic output.

## Test/build signals

Build signals include successful compilation of every translation unit that includes the table with a `SENSE_CODE` definition. Runtime signals include SCSI sense logs printing expected text for common ASC/ASCQ values such as invalid opcode, invalid field in CDB, medium not present, write protected, protection errors, and zoned block resource or boundary errors.
