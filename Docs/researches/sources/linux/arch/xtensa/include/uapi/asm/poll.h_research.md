# Research: sources/linux/arch/xtensa/include/uapi/asm/poll.h

## Purpose
- Adds Xtensa-specific poll event aliases on top of the generic poll UAPI.

## Important APIs/Data Structures
- `POLLWRNORM`, `POLLWRBAND`, and `POLLREMOVE`, then inclusion of `asm-generic/poll.h`.

## Control Flow
- The only local policy is the numeric definition of a few compatibility event bits before deferring to the generic poll set.

## Dependencies
- Depends on `asm-generic/poll.h`.

## Integration Points
- Used by userspace poll/select code and any driver UAPI that reports these bits.

## Risks
- Event-bit ABI drift can cause userspace readiness misinterpretation without any compile-time warning.

## Test/Build Signals
- Build signal is successful UAPI export and poll-constant inclusion by libc.
