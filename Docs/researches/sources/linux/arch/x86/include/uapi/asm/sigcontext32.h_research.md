# Research: sources/linux/arch/x86/include/uapi/asm/sigcontext32.h

## Purpose
Provides the x86 include-path alias for 32-bit signal context definitions.

## Important APIs/Data Structures
Its substantive API is the inclusion of `asm/sigcontext.h` under a dedicated guard.

## Control Flow
Compile-time only; it redirects consumers that want the 32-bit-named header to the shared signal-context definitions.

## Dependencies
Directly depends on `asm/sigcontext.h`.

## Integration Points
Maintains compatibility for codebases or toolchains that include the 32-bit-specific header name.

## Risks
Low local risk, but inclusion-path stability matters for compat tooling and headers.

## Test/Build Signals
Build signal is successful inclusion by 32-bit-aware userspace components.
