# Research: sources/linux/arch/sparc/include/uapi/asm/socket.h

## Purpose
Defines SPARC socket-level `setsockopt`/`getsockopt` constants and time-related compatibility aliases.

## Important APIs/Data Structures
- `SOL_SOCKET` and a large set of `SO_*` options, including core socket flags, Linux-specific options, timestamping variants, busy-poll options, BPF attach/detach options, and device-memory controls.
- Conditional userspace aliases map `SO_TIMESTAMP`, `SO_TIMESTAMPNS`, `SO_TIMESTAMPING`, `SO_RCVTIMEO`, and `SO_SNDTIMEO` to old or new numbers depending on ABI/time type size.
- `SCM_*` aliases such as `SCM_WIFI_STATUS`, `SCM_TXTIME`, and `SCM_TIMESTAMPING_PKTINFO` are also defined.

## Control Flow
Userspace passes these option numbers to socket syscalls; the conditional aliases in the non-kernel section choose the correct legacy or time64 encoding at compile time.

## Dependencies
Depends on `<linux/posix_types.h>` and `<asm/sockios.h>`.

## Integration Points
Used by networking UAPI consumers and socket option handlers. The time-option alias logic is part of the architecture’s time64 compatibility surface.

## Risks
Large ABI surface and subtle time-ABI selection logic. The compile-time `sizeof(time_t)` branching means mismatched libc/kernel assumptions can surface as wrong option numbers for timestamp/timeouts.

## Test/Build Signals
Build signal is correct preprocessing for 32-bit and 64-bit SPARC userland. Runtime validation is correct socket option behavior.
