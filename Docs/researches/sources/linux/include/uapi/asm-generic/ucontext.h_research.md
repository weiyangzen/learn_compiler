# Research: sources/linux/include/uapi/asm-generic/ucontext.h

## Purpose
This header defines the generic userspace `struct ucontext` used to describe signal-time execution context and linked user contexts. It is part of the signal frame ABI visible to signal handlers and libc context APIs.

## Important APIs and Data Structures
`struct ucontext` contains `uc_flags`, `uc_link`, `uc_stack`, `uc_mcontext`, and `uc_sigmask`. The stack field uses `stack_t`, the machine context uses architecture-provided `struct sigcontext`, and the signal mask uses `sigset_t`. The mask is intentionally last for extensibility.

## Control Flow
There is no control flow or conditional compilation besides the include guard. Runtime behavior is provided by signal delivery and return code that populate and consume this structure.

## Dependencies
This header assumes `stack_t`, `struct sigcontext`, and `sigset_t` have already been declared by including the appropriate architecture signal and sigcontext headers before or around this file. It does not include them directly.

## Integration Points
`ucontext` is passed to `SA_SIGINFO` signal handlers as the third argument, appears in signal frames, and is used by libc functions historically associated with user context switching. It integrates tightly with architecture register-save formats through `uc_mcontext`.

## Risks
The structure layout is ABI. Reordering fields or moving `uc_sigmask` would break signal-frame parsing by libc, debuggers, unwinding code, and crash handlers. Because dependencies are implicit, include ordering matters for standalone consumers.

## Test and Build Signals
Signals include signal-frame ABI tests, architecture signal delivery and `rt_sigreturn` tests, libc context tests, unwinder tests, and header compilation in combinations that include architecture `sigcontext` definitions.
