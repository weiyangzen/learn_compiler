# Research: sources/linux/include/linux/byteorder/generic.h

## Purpose
Provides generic kernel byteorder aliases and helpers layered on top of architecture-provided `__cpu_to_*` and `__*_to_cpu` primitives.

## Important APIs/Data Structures
Defines public conversion macros for little- and big-endian 16/32/64-bit values, pointer forms, in-place forms, network-order aliases `htonl`, `ntohl`, `htons`, `ntohs`, endian add helpers, array conversion helpers, and little/big endian memcpy helpers.

## Control Flow
Most operations are macro aliases. Inline helpers convert to CPU order, modify or copy values, then convert back to the target endian representation.

## Dependencies
Requires lower-level byteorder primitives to be defined before inclusion, typically by UAPI or architecture byteorder headers.

## Integration Points
Used globally in protocol, filesystem, block, device, and firmware code that reads or writes fixed-endian data.

## Risks
Pointer conversion macros can be used on unaligned data but may be slow; callers should prefer unaligned helpers where appropriate. Missing architecture primitives cause compile failures.

## Test/Build Signals
Cross-endian builds are the main signal. Tests should cover constant folding, pointer and in-place conversions, arrays, and network-order aliases.
