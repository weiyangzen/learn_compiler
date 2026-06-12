# Research: sources/linux/drivers/scsi/scsi_common.c

## Purpose

This file provides common SCSI helper functions shared by initiator and target code. It contains command-size metadata, device type strings, persistent reservation type conversion, LUN encoding/decoding, sense-data normalization/search/build helpers, and helpers for setting sense information and field-pointer descriptors.

## Important APIs/Data Structures

- `scsi_command_size_tbl`: exported command group to CDB length table.
- `scsi_device_type()`: maps peripheral device type values to fixed-width strings used in `/proc/scsi/scsi` ABI output.
- `scsi_pr_type_to_block()` and `block_pr_type_to_scsi()`: convert persistent reservation enums between SCSI and block layers.
- `scsilun_to_int()` and `int_to_scsilun()`: convert between `struct scsi_lun` byte format and host integer representation.
- `scsi_normalize_sense()`: extracts response code, sense key, ASC, ASCQ, and additional length from fixed or descriptor sense buffers.
- `scsi_sense_desc_find()`: locates a descriptor of a requested type in descriptor-format sense data.
- `scsi_build_sense_buffer()`: creates fixed or descriptor sense data with key/ASC/ASCQ.
- `scsi_set_sense_information()`: sets the information field in fixed or descriptor sense data.
- `scsi_set_sense_field_pointer()`: sets field-pointer sense-key-specific information.

## Control Flow

Most functions are direct conversions or buffer formatters. `scsi_normalize_sense()` clears the output header, validates the input and response code, branches between descriptor and fixed sense formats, bounds-checks each field by buffer length, and returns whether valid sense data was found.

`scsi_sense_desc_find()` validates descriptor sense format and additional length, then walks descriptors by their length byte until it finds the requested descriptor type or encounters a short descriptor. The sense setter helpers branch on response code: descriptor format finds or appends descriptors and updates additional length; fixed format writes the legacy field positions directly.

## Dependencies

The file depends on Linux core helpers, errno/module support, unaligned big-endian access helpers, `uapi/linux/pr.h` reservation types, and `scsi/scsi_common.h` definitions for sense headers, LUNs, and reservation enums.

## Integration Points

- SCSI initiator and target code can use these exported helpers without depending on higher-level midlayer internals.
- `/proc/scsi/scsi` indirectly depends on stable strings from `scsi_device_type()`.
- Block persistent reservation support integrates through the reservation type conversion helpers.
- Sense construction and parsing helpers integrate with command completion, error reporting, target emulation, and passthrough paths.

## Risks

- `scsi_device_types[]` entries are ABI-visible through `/proc/scsi/scsi`; existing strings must not be changed.
- LUN conversion intentionally packs an 8-byte SCSI LUN into integer ordering; callers must check truncation before using narrower values.
- Sense setters update descriptor lengths before checking final buffer capacity in some paths, so callers should provide adequately sized buffers and handle `-EINVAL`.
- Descriptor parsing must tolerate malformed device data; the short-descriptor break avoids overrun but can hide trailing malformed content.
- Reservation conversion returns zero for unknown enum values, which callers must treat carefully.

## Test/Build Signals

- Build signals include successful export of shared symbols and compatibility with initiator/target include paths.
- Unit-style tests should cover fixed and descriptor sense normalization, descriptor search with malformed lengths, information and field-pointer setting with too-small buffers, LUN round trips, and reservation enum conversions.
- ABI regression checks should ensure existing `scsi_device_type()` strings remain unchanged.
