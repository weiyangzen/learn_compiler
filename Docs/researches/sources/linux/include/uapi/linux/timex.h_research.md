# Research: sources/linux/include/uapi/linux/timex.h

## Purpose
`timex.h` defines the NTP/clock discipline adjtimex ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `timex, timeval, __kernel_timex_timeval, __kernel_timex`; ioctl or command macros `none declared in this header`; and notable constants/attributes `NTP_API, ADJ_OFFSET, ADJ_FREQUENCY, ADJ_MAXERROR, ADJ_ESTERROR, ADJ_STATUS, ADJ_TIMECONST, ADJ_TAI, ADJ_SETOFFSET, ADJ_MICRO, ADJ_NANO, ADJ_TICK, ADJ_OFFSET_SINGLESHOT, ADJ_OFFSET_SS_READ, and 33 more`.
The header exposes 48 preprocessor definitions, 4 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
adjtimex/clock_adjtime exchange timex or __kernel_timex with modes, offsets, frequencies, max/estimated errors, status bits, precision, tolerance, PPS statistics, TAI, and time values. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/time.h>. These are the only dependencies visible in the listed source file.

## Integration points
includes linux/time.h and underpins time synchronization daemons such as NTP/PTP clients. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
units depend on ADJ_MICRO/ADJ_NANO and status bits; old and new structures differ for time fields, so compat and y2038 paths must be exact. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/timex.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
