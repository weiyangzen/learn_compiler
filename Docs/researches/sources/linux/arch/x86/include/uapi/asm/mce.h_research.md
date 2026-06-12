# Research: sources/linux/arch/x86/include/uapi/asm/mce.h

## Purpose
Exposes the userspace ABI for x86 machine-check records and the `/dev/mcelog`-style ioctls used to query log properties.

## Important APIs/Data Structures
`struct mce` plus ioctls `MCE_GET_RECORD_LEN`, `MCE_GET_LOG_LEN`, and `MCE_GETCLEAR_FLAGS` are the core interface.

## Control Flow
Userspace reads or interprets machine-check records according to `struct mce`, and uses the ioctls to discover buffer sizing or clear-state conventions.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`. It integrates with machine-check handling code in the kernel and userspace diagnostic tools.

## Integration Points
Acts as the ABI bridge from the x86 MCE subsystem to logging/diagnostic utilities.

## Risks
Incorrect record layout would misreport hardware errors. Since MCE data is operationally important during fault analysis, ABI accuracy matters even though the header is small.

## Test/Build Signals
Build signal is header export. Runtime signal is successful reading and decoding of MCE records by userspace tools.
