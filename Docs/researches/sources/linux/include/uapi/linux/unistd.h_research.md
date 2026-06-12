# Research: sources/linux/include/uapi/linux/unistd.h

## Purpose
This header is the generic Linux UAPI include point for architecture-specific syscall numbers.

## Important APIs/Data Structures
It does not define structures or constants directly. Its exported behavior is `#include <asm/unistd.h>`.

## Control Flow
There is no runtime flow. During preprocessing, the architecture's syscall number header is selected and included.

## Dependencies
It depends entirely on the architecture-provided `asm/unistd.h`.

## Integration Points
It integrates generic userspace source with per-architecture syscall number definitions.

## Risks
Consumers must not assume syscall numbers are architecture-independent. Any build environment using this header must provide the matching asm UAPI include path.

## Test/Build Signals
Build validation is compiling a userspace source that includes `linux/unistd.h` for the target architecture and references known `__NR_*` definitions.
