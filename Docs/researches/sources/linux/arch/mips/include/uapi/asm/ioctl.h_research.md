# Research: sources/linux/arch/mips/include/uapi/asm/ioctl.h

## Purpose
Defines the MIPS-specific ioctl bit allocation parameters and includes the generic ioctl helpers. It sets the encoding contract for request numbers.

## Important APIs/Data Structures
Prominent macros/constants: `_IOC_SIZEBITS`, `_IOC_DIRBITS`, `_IOC_NONE`, `_IOC_READ`, `_IOC_WRITE`.

## Control Flow
Compile-time constants only.

## Dependencies
Direct dependencies: `asm-generic/ioctl.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by userspace and kernel code that builds or decodes ioctl request numbers.

## Risks
ABI critical because encoding-width mistakes scramble ioctl command decoding.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
