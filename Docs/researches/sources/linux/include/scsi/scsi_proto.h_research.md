# Research: sources/linux/include/scsi/scsi_proto.h

## Purpose
`scsi_proto.h` collects public SCSI protocol constants and wire structures used by initiator and target code. It defines opcodes, service actions, status codes, sense keys, device types, protocol identifiers, LUN representation, stream/io-advice descriptors, ALUA access states, ZBC zone values, and support levels.

## Important APIs/Data Structures
- Opcode constants cover 6/10/12/16/32-byte commands, variable-length commands, ATA pass-through, security, maintenance, persistent reservation, ZBC, and vendor-specific ranges.
- `struct scsi_varlen_cdb_hdr` describes the common variable-length CDB prefix.
- `enum sam_status` defines SAM status values.
- Sense key and device type macros define standard SCSI values and modalias-sensitive type formatting.
- `enum scsi_protocol` identifies transport protocols such as FCP, SPI, SRP, iSCSI, SAS, and ATA.
- `struct scsi_lun`, `struct scsi_io_group_descriptor`, `struct scsi_stream_status`, and `struct scsi_stream_status_header` define protocol-visible layouts with size assertions.
- ZBC and ALUA constants define zone reporting, zone conditions/types, and access states.

## Control Flow
This header has no runtime logic. It supplies constants and packed/size-checked structures that command builders, parsers, target emulation, passthrough, and debug code use to encode and decode protocol data.

## Dependencies
It depends on Linux build assertions and integer types. It is intentionally common to initiator and target code.

## Integration Points
Nearly all SCSI core, transport, and upper-level drivers use these constants to build CDBs, parse status/sense, expose modaliases, and implement protocol-specific commands. `scsi_common.h` uses the variable-length CDB header and command constants.

## Risks
Changing numeric constants or struct layouts would break protocol compatibility and userspace assumptions. Device type formatting is noted as modalias-sensitive. Endianness bitfields in descriptor structs must match wire expectations.

## Test/Build Signals
Build signals include static assertions for descriptor sizes and broad compilation of initiator/target code. Runtime signals include correct command opcode generation, status parsing, ALUA/ZBC behavior, device modalias matching, and passthrough command handling.
