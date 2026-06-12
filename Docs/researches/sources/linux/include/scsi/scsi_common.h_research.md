# Research: sources/linux/include/scsi/scsi_common.h

## Purpose
`scsi_common.h` contains helpers shared by SCSI initiator and target code. It covers persistent reservation type translation, CDB sizing, command control-byte lookup, device type names, LUN encoding, and normalized sense headers.

## Important APIs/Data Structures
- `enum scsi_pr_type` maps SCSI persistent reservation types to block-layer reservation types.
- `block_pr_type_to_scsi()` and `scsi_pr_type_to_block()` translate reservation APIs.
- `scsi_varlen_cdb_length()`, `COMMAND_SIZE`, `scsi_command_size()`, and `scsi_command_control()` parse CDB lengths/control bytes.
- `struct scsi_sense_hdr` stores normalized fixed or descriptor sense fields.
- Sense helpers include `scsi_sense_valid()`, `scsi_normalize_sense()`, `scsi_build_sense_buffer()`, `scsi_set_sense_information()`, `scsi_set_sense_field_pointer()`, and `scsi_sense_desc_find()`.
- `int_to_scsilun()` and `scsilun_to_int()` convert between integer and protocol LUN formats.

## Control Flow
Command preparation paths use CDB sizing helpers before dispatch. Error and passthrough paths normalize raw sense into `scsi_sense_hdr`, inspect validity, and optionally build sense buffers for synthetic failures. Reservation code translates between block and SCSI reservation types before issuing protocol commands.

## Dependencies
The header depends on Linux types, UAPI persistent reservation definitions, and `scsi_proto.h`.

## Integration Points
Both SCSI initiator and target code include this header. It also supports block persistent reservation operations, SCSI EH sense checking, SG passthrough, and command formatting/debug paths.

## Risks
Variable-length CDB parsing trusts the CDB header layout, so callers must ensure buffers are large enough. Sense normalization must preserve raw buffers when detailed descriptor data is needed. Reservation type mismatches can alter multipath or clustered-storage semantics.

## Test/Build Signals
Build signals include initiator and target code compiling against shared helpers. Runtime signals include correct command length detection, LUN conversion, persistent reservation translation, normalized sense reporting, and synthetic sense buffer construction.
