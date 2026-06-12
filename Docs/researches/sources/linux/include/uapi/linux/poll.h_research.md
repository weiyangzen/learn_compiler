# Research: sources/linux/include/uapi/linux/poll.h

## Purpose
Re-exports architecture-specific poll event definitions through the common Linux UAPI path.

## Important APIs/Data Structures
This file contains only `#include <asm/poll.h>`; the actual `POLLIN`, `POLLOUT`, `POLLERR`, and related event masks come from the architecture UAPI header.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: none found in this header.

## Control Flow
Userspace includes `linux/poll.h`; preprocessing resolves to the architecture definitions, which are then used with `poll`, `ppoll`, epoll translations, and driver poll callbacks.

## Dependencies
Depends entirely on `asm/poll.h` being available in exported architecture headers. Direct includes: `asm/poll.h`.

## Integration Points
Common include path for libc, direct syscall users, device tests, and any code that wants Linux poll constants without including the architecture header directly.

## Risks
The risk is accidental divergence between common and architecture UAPI exports. Because this is a forwarding header, include-order and header-install packaging are the main concerns.

## Test/Build Signals
Signals include exported-header install checks and tiny userspace compile tests including `linux/poll.h` on every architecture.
