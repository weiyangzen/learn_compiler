# Research: sources/linux/include/uapi/linux/tty_flags.h

## Purpose
This header exports serial and TTY async flag bit positions and masks that are visible through userspace-facing serial configuration structures.

## Important APIs/Data Structures
`ASYNCB_*` constants define bit numbers for user-visible flags such as hangup notification, special speed selection, low latency, and buggy UART handling. `ASYNC_*` constants provide masks. Aggregate masks include `ASYNC_FLAGS`, `ASYNC_DEPRECATED`, `ASYNC_USR_MASK`, and `ASYNC_SPD_MASK`. Non-kernel builds also see legacy internal masks for old userspace compatibility.

## Control Flow
Userspace reads or writes serial configuration flags, typically through ioctl-driven serial structures. Kernel code validates user-changeable bits and maps selected speed or behavior bits into TTY port handling.

## Dependencies
The file is self-contained.

## Integration Points
It integrates userspace serial utilities with the TTY and serial core flag model.

## Risks
Some flags are obsolete but still part of the ABI surface. Mask definitions determine what userspace may modify, so changing them can alter long-standing serial behavior.

## Test/Build Signals
Build tests should include userspace compilation of serial tools. Runtime signals include preservation of allowed bits and masking of internal or deprecated flags where the serial driver enforces that behavior.
