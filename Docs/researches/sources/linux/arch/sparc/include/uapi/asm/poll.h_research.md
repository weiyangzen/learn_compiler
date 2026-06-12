# Research: sources/linux/arch/sparc/include/uapi/asm/poll.h

## Purpose
Adds SPARC-specific `poll(2)` event aliases on top of the generic poll ABI.

## Important APIs/Data Structures
- `POLLWRNORM`, `POLLWRBAND`, `POLLMSG`, `POLLREMOVE`, and `POLLRDHUP` are defined before including `<asm-generic/poll.h>`.

## Control Flow
No local runtime flow; the header supplies numeric event bits used by poll/select APIs.

## Dependencies
Depends on the generic poll header.

## Integration Points
Used by libc, kernel UAPI consumers, and drivers that expose poll event masks to userspace.

## Risks
ABI-visible bit assignments must remain stable and compatible with the generic poll definitions.

## Test/Build Signals
Build signal is successful inclusion and agreement on poll event numbers.
