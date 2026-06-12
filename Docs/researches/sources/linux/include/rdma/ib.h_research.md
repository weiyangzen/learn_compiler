# Research: sources/linux/include/rdma/ib.h

## Purpose
`ib.h` provides basic InfiniBand address socket definitions and a safety helper for legacy file access paths. It is a compact common header for AF_IB address handling.

## Important APIs/Data Structures
- `struct ib_addr` stores a 16-byte IB address with 8-, 16-, 32-, and 64-bit views plus aliases for subnet prefix and interface ID.
- Inline helpers `ib_addr_any()`, `ib_addr_loopback()`, `ib_addr_set()`, and `ib_addr_cmp()` inspect or populate addresses.
- `struct sockaddr_ib` defines an AF_IB socket address with pkey, flowinfo, IB address, service ID, SID mask, and scope ID.
- `ib_safe_file_access()` restricts legacy write-as-ioctl access by checking that the file credential equals the current credential.

## Control Flow
Callers construct or compare `ib_addr` values with inline helpers. Legacy character-device paths can call `ib_safe_file_access()` before honoring a write-based command, rejecting contexts where a file descriptor is being written by a different credential context.

## Dependencies
The header includes Linux types, scheduler/current task, credentials, user access, and file structures.

## Integration Points
This file connects RDMA/IB socket addressing to kernel networking and uverbs-style legacy file operations. `sockaddr_ib` is the address payload used by AF_IB-aware code.

## Risks
The address helpers assume network-byte-order words where appropriate. `ib_safe_file_access()` is a narrow mitigation for unsafe legacy APIs and should not be treated as a general authorization check.

## Test/Build Signals
Build signals are consumers compiling AF_IB address code. Unit-level signals include correct any/loopback comparisons, address word assignment, and rejection of unsafe file access in credential-mismatch tests.
