# Research: sources/linux/drivers/scsi/constants.c

## Purpose

`constants.c` provides lookup tables and exported helpers that translate SCSI opcodes, service actions, sense keys, additional sense codes, host-byte results, and SCSI midlayer return values into human-readable strings. It supports diagnostics and logging across the SCSI stack.

## Important APIs and Data Structures

- `cdb_byte0_names[]` maps common SCSI CDB opcode byte values to command names.
- `struct value_name_pair` and `struct sa_name_list` represent service-action lookup tables.
- Service-action arrays cover maintenance in/out, persistent reserve in/out, service action in/out, third-party copy, and variable-length commands.
- `scsi_opcode_sa_name()` returns both the base CDB name and, when applicable, a service-action name.
- `additional[]` and `additional_text` are generated from `sense_codes.h`; the code stores code/size entries plus one packed NUL-separated string blob to reduce memory footprint.
- `additional2[]` covers ASC/ASCQ ranges that require formatted suffixes.
- `snstext[]`, `hostbyte_table[]`, and `scsi_mlreturn_arr[]` back exported lookup helpers.
- Exported symbols are `scsi_sense_key_string()`, `scsi_extd_sense_format()`, `scsi_hostbyte_string()`, and `scsi_mlreturn_string()`.

## Control Flow

`scsi_opcode_sa_name()` first rejects vendor-specific opcodes, optionally fills `cdb_name` from `cdb_byte0_names[]`, finds a matching service-action table by opcode, and scans that table for the requested service action. It returns true if the opcode has a service-action table, even if the specific service action was not found.

`scsi_sense_key_string()` bounds-checks the sense key against `snstext[]` and returns NULL for unknown keys. `scsi_extd_sense_format()` builds a 16-bit ASC/ASCQ code, linearly scans the generated `additional[]` table while accumulating an offset into `additional_text`, then falls back to range-based `additional2[]` entries and sets an optional formatting prefix. `scsi_hostbyte_string()` derives the host-byte portion of a SCSI result with `host_byte()` and maps it to `hostbyte_table[]`. `scsi_mlreturn_string()` linearly scans named SCSI midlayer return constants.

## Dependencies

- SCSI public headers provide opcode constants, result-byte helpers, host status values, and midlayer return constants.
- `sense_codes.h` is included twice with different `SENSE_CODE` macro definitions to generate the compact ASC/ASCQ table and packed strings.
- The functions are exported for use by other kernel SCSI code and drivers.

## Integration Points

- SCSI debug, error handling, and driver logging use these helpers to produce readable diagnostics.
- `ch.c` in this work item indirectly connects through `scsi_print_sense_hdr()`, which relies on the broader SCSI sense formatting infrastructure.
- Exported symbols make this file a shared SCSI-library component rather than a device driver.

## Risks

- The packed `additional_text` offset depends on `additional[]` entry sizes being generated in exactly the same order as the string blob; edits to the macro pattern can desynchronize lookups.
- Lookup tables are linear. This is acceptable for diagnostic paths but would be undesirable in hot I/O paths.
- `scsi_opcode_sa_name()` initializes only `*cdb_name`; callers must initialize or tolerate unchanged `*sa_name` when no service action match is found.
- Vendor-specific opcodes intentionally return false even if a numeric opcode exists in the byte range.
- String tables reflect SCSI standards at the time of update; newer opcodes or ASC/ASCQ values may be absent unless tables are maintained.

## Test and Build Signals

- Build signals include successful inclusion of `sense_codes.h` in both macro modes and export of all four helper symbols.
- Unit-style validation can call each lookup with known opcodes, service actions, sense keys, ASC/ASCQ pairs, host-byte results, and midlayer return codes.
- Regression checks should cover unknown values returning NULL or false as appropriate, range-based `additional2[]` formatting, and packed-table offsets around the first and last generated sense-code entries.
