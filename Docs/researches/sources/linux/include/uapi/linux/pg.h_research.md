# Research: sources/linux/include/uapi/linux/pg.h

## Purpose
This header defines the userspace buffer protocol for the generic ATAPI packet driver for parallel port ATAPI devices. The interface intentionally uses read/write buffers rather than ioctls.

## Important APIs/Data Structures
`PG_MAGIC`, `PG_RESET`, and `PG_COMMAND` identify request type. `PG_MAX_DATA` caps per-operation transfer data at 32768 bytes. `struct pg_write_hdr` prefixes writes with magic, function, transfer length, timeout, and a 12-byte ATAPI packet. `struct pg_read_hdr` prefixes reads with magic, SCSI sense key/status, device transfer length, command duration, and padding.

## Control Flow
For normal commands, userspace writes a buffer containing `pg_write_hdr` plus any outbound data to `/dev/pgN`, then immediately reads a response containing `pg_read_hdr` plus returned data and status. A reset is a special write-only operation using `PG_RESET`; no follow-up read is expected or permitted.

## Dependencies
The header is self-contained and defines no ioctls. It assumes fixed 12-byte ATAPI command packets.

## Integration Points
It integrates with legacy parallel-port ATAPI device nodes and tools modeled loosely after SCSI generic workflows but using this distinct write/read protocol.

## Risks
Command sequencing is strict: read without a pending command fails, and reset must not be followed by read. Transfers are copied through an internal buffer and limited by `PG_MAX_DATA`. The magic byte allows future protocol changes, so callers must set and check it.

## Test/Build Signals
Build tests verify struct definitions. Runtime tests need compatible `/dev/pgN` hardware or emulation and should cover reset, a harmless inquiry-like command, max transfer rejection, timeout behavior, and read/write sequencing errors.
