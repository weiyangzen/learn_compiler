# Research: sources/linux/arch/alpha/include/asm/mce.h

## Purpose
This header defines common Alpha machine-check frame structures for EV5/EV6-class processors.

## Important APIs/data structures
- `struct el_common`: shared logout header fields including size, retry/second-error flags, processor/system offsets, code, and revision.
- `struct el_common_EV5_uncorrectable_mcheck`: large-format EV5 uncorrectable machine-check payload.
- `struct el_common_EV6_mcheck`: EV6 machine-check payload with internal register snapshots.

## Control flow
No runtime logic is defined; these layouts allow machine-check handlers to parse processor-provided logout areas consistently.

## Dependencies
- Basic integer types and surrounding machine-check handling code.

## Integration points
- Included by chipset headers such as `core_mcpcia.h` and by Alpha machine-check code.
- Provides the processor-common portion of larger platform-specific logout frames.

## Risks
- Firmware/hardware ABI sensitivity is high; field order and width must match PAL logout formats.

## Test/build signals
- Build signal is successful machine-check code compilation.
- Runtime signals include meaningful decoding of EV5/EV6 machine-check events.
