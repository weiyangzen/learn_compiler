# Research: sources/linux/drivers/s390/cio/ioasm.h

## Purpose
`ioasm.h` declares the C wrappers around s390 channel-subsystem assembly instructions.

## Important APIs and Data Structures
- Declares `stsch`, `msch`, `tsch`, `ssch`, `csch`, `tpi`, `chsc`, `rsch`, `hsch`, `xsch`, and `stcrw`.
- Uses `struct subchannel_id`, `struct schib`, `struct irb`, `union orb`, `struct tpi_info`, and `struct crw`.

## Control Flow
- No executable control flow is defined here; implementation is in `ioasm.c`.
- Callers treat these declarations as the low-level hardware instruction boundary.

## Dependencies
- Includes s390 CHPID, SCHID, CRW, TPI, and ORB declarations.
- Must stay synchronized with `ioasm.c` signatures.

## Integration Points
- Included by CIO device, CSS, EADM, QDIO setup, and tracing code that needs direct instruction wrappers.
- Serves as the narrow API boundary between hardware instruction assembly and higher-level state machines.

## Risks
- Signature drift would break low-level callers or trace wrappers.
- Missing export in `ioasm.c` for a declared function is acceptable for in-kernel local use but matters for modules.

## Test/Build Signals
- Header build is validated by compiling all CIO users.
- Link checks should catch missing implementations for declared wrappers.
