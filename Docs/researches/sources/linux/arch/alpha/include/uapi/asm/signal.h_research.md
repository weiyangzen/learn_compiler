# Research: sources/linux/arch/alpha/include/uapi/asm/signal.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `signal.h`.

## Important APIs/Data Structures
- Important data structures: `siginfo, sigaction, sigaltstack, sigstack`.
- Important macros/constants: `_UAPI_ASMAXP_SIGNAL_H, NSIG, SIGHUP, SIGINT, SIGQUIT, SIGILL, SIGTRAP, SIGABRT`.

## Control Flow
- Macro definitions such as `_UAPI_ASMAXP_SIGNAL_H, NSIG, SIGHUP, SIGINT` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `linux/types.h`.
- Includes `asm-generic/signal-defs.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
