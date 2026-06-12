# Research: sources/linux/arch/s390/include/uapi/asm/schid.h

## Purpose
Defines the packed userspace representation of an s390 subchannel identifier.

## Important APIs/data structures
`struct subchannel_id` is the only data structure. It encodes `cssid`, `ssid`, the measurement bit `m`, a constant `one` bit, and the 16-bit `sch_no` in a 32-bit packed, 4-byte-aligned bitfield.

## Control flow
There is no runtime logic. Code that exchanges channel subsystem identifiers reads and writes the individual bitfields in this structure.

## Dependencies
Depends on `linux/types.h`. It is excluded from assembler consumers via `__ASSEMBLER__`.

## Integration points
Used by channel-I/O adjacent UAPIs and any tooling that needs to pass or display a subchannel address in the same bit layout the kernel expects.

## Risks
Bitfield layout is compiler- and endianness-sensitive, so this file must remain consistent with established s390 conventions. Any change would break binary interoperability with channel-related interfaces.

## Test/build signals
Primary signal is successful inclusion in headers that expose channel IDs. Runtime confidence comes from correct subchannel addressing in I/O-control paths.
