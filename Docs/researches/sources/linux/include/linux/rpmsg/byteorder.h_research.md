# Research: sources/linux/include/linux/rpmsg/byteorder.h

## Purpose
This header centralizes conversion between CPU integer types and rpmsg wire integer types. It lets rpmsg transports select little-endian or big-endian message encoding.

## Important APIs/Data Structures
The important functions are `rpmsg_is_little_endian()`, `__rpmsg16_to_cpu()`, `__cpu_to_rpmsg16()`, `__rpmsg32_to_cpu()`, `__cpu_to_rpmsg32()`, `__rpmsg64_to_cpu()`, and `__cpu_to_rpmsg64()`. The typed values come from `uapi/linux/rpmsg_types.h`.

## Control Flow
Callers pass a boolean endian selector plus a typed rpmsg value or CPU value. The helper dispatches to the matching little-endian or big-endian conversion and uses `__force` casts to cross sparse-tagged types intentionally.

## Dependencies
The file depends on `linux/types.h`, endian conversion helpers made available through kernel headers, and `uapi/linux/rpmsg_types.h`. `__LITTLE_ENDIAN` determines the default transport endianness helper.

## Integration Points
`linux/rpmsg.h` wraps these helpers with `struct rpmsg_device` awareness, using `rpdev->little_endian` when a device is available. Name service and transport-specific rpmsg structures use these conversions for address and flag fields.

## Risks
Wrong endian selection will corrupt addresses, flags, or payload fields without necessarily failing compilation. Sparse type casts are deliberate; ad hoc casts outside these helpers would reduce type checking.

## Test/Build Signals
Build on little- and big-endian configurations if available. Unit-level coverage should round-trip 16/32/64-bit values through both endian modes and verify sparse-clean use of `__rpmsg*` types.
