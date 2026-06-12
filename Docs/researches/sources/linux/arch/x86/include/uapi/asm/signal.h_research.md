# Research: sources/linux/arch/x86/include/uapi/asm/signal.h

## Purpose
Defines x86 userspace signal numbers, `sigset_t`, `sigaction`, alternate-stack ABI, and a few architecture-specific signal constants.

## Important APIs/Data Structures
Important items are `NSIG`, the standard signal number macros, `SIGRTMIN/SIGRTMAX`, `SA_RESTORER`, stack-size constants `MINSIGSTKSZ` and `SIGSTKSZ`, `struct sigaction`, and `sigaltstack`/`stack_t`.

## Control Flow
Userspace and kernel both rely on these values when installing handlers, building signal masks, setting alternate stacks, and restoring execution. The header itself only declares the ABI surface.

## Dependencies
Includes Linux types/compiler helpers and `asm-generic/signal-defs.h`. It is closely paired with `sigcontext.h` and `ucontext.h`.

## Integration Points
This is the core x86 signal userspace ABI consumed by libc, runtimes, debuggers, and the kernel’s signal-delivery code.

## Risks
Signal-number stability is fundamental ABI. `sigaction` layout and `SA_RESTORER` semantics are also sensitive because they affect handler invocation and return trampolines.

## Test/Build Signals
Build signal is ubiquitous UAPI inclusion. Runtime signal is correct signal delivery, masking, handler registration, and alternate-stack behavior.
