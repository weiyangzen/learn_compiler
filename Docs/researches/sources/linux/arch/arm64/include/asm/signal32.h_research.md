# Research: sources/linux/arch/arm64/include/asm/signal32.h

## Purpose
This header defines the compat AArch32 signal frame and ucontext layout used by arm64 when delivering signals to 32-bit tasks.

## Important APIs/data structures
The main data structures are `compat_sigcontext`, `compat_ucontext`, `compat_sigframe`, and `compat_rt_sigframe`. It also declares `compat_setup_frame()`, `compat_setup_rt_frame()`, and `compat_setup_restart_syscall()`. When `CONFIG_COMPAT` is disabled, those functions become inline stubs returning `-ENOSYS` or doing nothing.

## Control flow
The file’s logic is mostly compile-time gating. Under compat builds, it defines the exact AArch32-visible frame layout, including the 8-byte-aligned `uc_regspace` buffer. Without compat, the inline stubs let callers compile without extra ifdefs while clearly signaling that the functionality is unavailable.

## Dependencies
It depends on `linux/compat.h` and the signal-related task/regs types available in surrounding headers.

## Integration points
Compat signal delivery, sigreturn, syscall restart, and ptrace/debugger support all depend on this layout. The frame format must match what 32-bit userspace expects on arm64 compat execution.

## Risks
This is user ABI. Field order, padding, or alignment mistakes would break signal handlers in compat tasks. The stub path must also remain consistent with the rest of compat-disabled kernel behavior.

## Test/build signals
Validation comes from running 32-bit arm binaries that receive signals, use alternate stacks, and perform sigreturn or restarted syscalls. The 8-byte alignment attribute on `uc_regspace` is an important structural signal in the declaration itself.
