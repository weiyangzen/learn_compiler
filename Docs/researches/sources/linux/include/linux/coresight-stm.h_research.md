# Research: sources/linux/include/linux/coresight-stm.h

## Purpose
Provides the kernel include wrapper for CoreSight STM UAPI definitions.

## Important APIs/Data Structures
This header directly includes `<uapi/linux/coresight-stm.h>` and adds only an include guard. The actual STM user-visible constants and structures are owned by the UAPI header.

## Control Flow
There is no runtime flow. Inclusion exposes STM UAPI definitions to kernel code.

## Dependencies
The only dependency is the UAPI CoreSight STM header.

## Integration Points
Kernel STM drivers and CoreSight code can include `linux/coresight-stm.h` to share the same definitions used by userspace interfaces.

## Risks
The wrapper must not add kernel-only definitions that conflict with UAPI semantics. Any UAPI change affects both userspace and kernel consumers.

## Test/Build Signals
Build STM-related CoreSight code. UAPI header installation and userspace compile tests help confirm the wrapped definitions remain stable.
