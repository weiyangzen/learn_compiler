# Research: sources/linux/arch/arm64/include/uapi/asm/signal.h

## Purpose
- Provides small ARM64-specific signal ABI constants before including the generic signal definitions.

## Important APIs/data structures
- `SA_RESTORER` is defined for AArch32 compatibility.
- `MINSIGSTKSZ` and `SIGSTKSZ` define public stack-size constants for signal handling.

## Control flow
- Compile-time only; user-space headers and programs consume the constants as part of the signal ABI.

## Dependencies
- Depends on `asm-generic/signal.h` for the remainder of the signal interface.

## Integration points
- Shared by libc and applications configuring alternate signal stacks.

## Risks
- Stack-size constants interact with evolving signal-frame size requirements, so stale values can cause undersized altstacks.

## Test/build signals
- Indirectly validated by signal stack tests and headers-install users.
