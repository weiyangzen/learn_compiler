# Research: sources/linux/include/uapi/linux/signal.h

## Purpose
`signal.h` provides the generic Linux UAPI wrapper for architecture signal definitions and signal-stack flags. It exposes alternate signal stack state bits common to userspace signal handling.

## Important APIs/Data Structures
The header includes architecture-specific `asm/signal.h` and `asm/siginfo.h`. It defines `SS_ONSTACK`, `SS_DISABLE`, `SS_AUTODISARM`, and `SS_FLAG_BITS`.

## Control Flow
There is no executable flow. Userspace passes alternate signal stack flags through `sigaltstack`, and the kernel reports or applies stack state during signal delivery. `SS_AUTODISARM` requests automatic disabling of the alternate stack while a handler runs.

## Dependencies
The header depends directly on architecture signal and siginfo UAPI headers, which provide signal numbers, `sigset_t`, `siginfo_t`, and related structures.

## Integration Points
Integration points include libc signal wrappers, crash handlers, coroutine runtimes, sandbox signal handling, and architecture-specific signal delivery code.

## Risks
Signal ABI is architecture-sensitive. Alternate stack flags must be masked with `SS_FLAG_BITS`, and userspace must not assume identical `siginfo_t` layout across architectures. Misusing `SS_AUTODISARM` can break nested signal or context-switching runtimes.

## Test/Build Signals
Signals include UAPI compile tests, `sigaltstack` flag validation, nested signal delivery tests, architecture signal ABI tests, and libc compatibility checks.

