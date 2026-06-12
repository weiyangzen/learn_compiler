# Research: sources/linux/fs/smb/common/smb1pdu.h

## Purpose
This header defines the minimal common SMB1 packet header shape and protocol magic used by shared SMB code. It is intentionally small in this subset, covering the SMB1 protocol identifier and the fixed header fields.

## Important APIs/Data Structures
- `SMB1_PROTO_NUMBER`: little-endian `0xff 'S' 'M' 'B'` protocol marker.
- `struct smb_hdr`: packed SMB1 header with command, status union, flags, PID/TID/UID/MID fields, and `WordCount`.
- The `Status` union exposes `CifsError` and `DosError` views over the same status bytes.

## Control Flow
There is no runtime control flow. The header contributes packed wire-format definitions that other code can include when parsing or generating SMB1 PDUs.

## Dependencies
The file depends on kernel integer and endian typedefs being available to consumers, plus the `__packed` annotation from the kernel environment.

## Integration Points
SMB transport, negotiation, demultiplexing, and compatibility code can use `SMB1_PROTO_NUMBER` to identify SMB1 frames and `struct smb_hdr` to inspect common header fields.

## Risks
- Packed wire structs must match the protocol exactly; padding or field type changes would break parsing.
- SMB1 is legacy and less secure than SMB2/SMB3, so new behavior should avoid expanding SMB1 dependency unless compatibility requires it.
- The file only defines the common header, not command-specific SMB1 payloads.

## Test/Build Signals
Compile-time checks come from consumers successfully including the header. Runtime signals include correct protocol detection of SMB1 frames and successful parsing of TID, UID, MID, command, and status fields in SMB1 compatibility tests.
