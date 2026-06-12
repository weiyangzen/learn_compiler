# Research: sources/linux/arch/s390/include/uapi/asm/signal.h

## Purpose
Defines s390-visible signal numbers, `sigaction` layout, alternate-stack type layout, and a few architecture-specific signal constants.

## Important APIs/data structures
Signal number macros from `SIGHUP` through `SIGSYS` establish the arch numbering. `SA_RESTORER`, `MINSIGSTKSZ`, and `SIGSTKSZ` expose arch-specific signal behavior. The UAPI `struct sigaction` is explicitly documented as the `rt_sigaction` shape, and `stack_t` models `sigaltstack`.

## Control flow
There is no code, but the comments explain an important compatibility path: older `sys_sigaction` used a different kernel structure, so this header intentionally standardizes only the `sys_rt_sigaction` userspace layout.

## Dependencies
Depends on `linux/types.h`, `linux/time.h`, and `asm-generic/signal-defs.h`.

## Integration points
Consumed directly by libc, signal trampolines, debuggers, and kernel signal code that copies `sigaction` and alternate-stack state across the ABI boundary.

## Risks
This header carries historical compatibility baggage. Any attempt to "simplify" the exposed `sigaction` fields risks reviving the old 31-bit vs 64-bit mismatch described in the comments.

## Test/build signals
Build signal is libc and userspace tool compatibility. Runtime signals are correct handler installation, alternate-stack behavior, and signal restart/restorer semantics.
