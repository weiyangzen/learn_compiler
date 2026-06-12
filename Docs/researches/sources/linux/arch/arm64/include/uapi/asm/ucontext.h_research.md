# Research: sources/linux/arch/arm64/include/uapi/asm/ucontext.h

## Purpose
- Defines the ARM64 `ucontext` layout exported to user-space signal handlers.

## Important APIs/data structures
- `struct ucontext` contains flags, linked context pointer, stack description, signal mask, explicit unused padding for glibc's 1024-bit sigset expectation, and the terminal `sigcontext` machine state.

## Control flow
- Signal delivery populates this structure and hands it to user-space handlers; libraries and applications read or preserve it during context manipulation.

## Dependencies
- Depends on Linux types and on the signal-context definitions transitively visible through surrounding headers.

## Integration points
- Part of the public signal ABI used by libc and unwinding or coroutine libraries.

## Risks
- The explicit padding for glibc's larger `sigset_t` expectation is easy to underestimate but critical for layout stability.

## Test/build signals
- Validated indirectly by signal handling and userspace ABI conformance tests.
