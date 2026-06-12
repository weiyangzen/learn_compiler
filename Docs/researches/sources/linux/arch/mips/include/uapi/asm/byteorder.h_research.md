# Research: sources/linux/arch/mips/include/uapi/asm/byteorder.h

## Purpose
Selects the correct userspace-visible byteorder header for the configured MIPS endianness. It is a thin ABI adapter.

## Important APIs/Data Structures
The file contributes an include path and guard but no additional API surface in this snapshot.

## Control Flow
Compile-time include selection only.

## Dependencies
Direct dependencies: `linux/byteorder/big_endian.h`, `linux/byteorder/little_endian.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by exported userspace headers and code that depends on the target endian model.

## Risks
ABI critical if wrong, but the failure mode is usually immediate and widespread.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
