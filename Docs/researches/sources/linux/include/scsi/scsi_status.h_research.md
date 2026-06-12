# Research: sources/linux/include/scsi/scsi_status.h

## Purpose
`scsi_status.h` defines SCSI message byte values and host status byte values used in packed SCSI command results.

## Important APIs/Data Structures
- `enum scsi_msg_byte` includes command-complete, extended message, disconnect, abort/reset/task management messages, tag messages, and legacy aliases.
- `enum scsi_host_status` includes `DID_OK`, connect/bus/timeout/target/abort/parity/error/reset statuses, passthrough and retry statuses, transport disruption/failfast, and marginal transport errors.

## Control Flow
Drivers and midlayer code encode target and host outcomes into the command result field. EH and SG/passthrough code decode these values to decide retry, reset escalation, fast failure, or normal completion.

## Dependencies
The header includes Linux types and `scsi_proto.h` for shared status context.

## Integration Points
`scsi.h` exposes `host_byte()` and uses these values in status predicates. `scsi_cmnd.h` maps message bytes to host bytes. Transport helpers such as FC and SRP return `DID_* << 16` readiness results.

## Risks
The host status numeric range preserves userspace compatibility, including an intentionally unused block. Reusing or renumbering values can break SG_IO consumers and driver error handling.

## Test/Build Signals
Build signals include SCSI core, transports, and SG code compiling against the enums. Runtime signals include correct host-byte reporting in SG_IO, EH retry/failfast behavior, and message-to-host-byte mapping.
