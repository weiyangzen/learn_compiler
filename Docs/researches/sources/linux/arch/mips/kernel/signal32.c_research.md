# Research: sources/linux/arch/mips/kernel/signal32.c

## Purpose
- Provides 32-bit compatibility syscall wrappers for signal suspension and `sigaction` handling on MIPS.
- Bridges compat userspace types to the generic signal core without reimplementing full frame construction.

## Important APIs/Data Structures
- `compat_sigset_t` and `struct compat_sigaction` are the user ABI objects consumed here.
- `sys32_sigsuspend()` forwards to `compat_sys_rt_sigsuspend()`.
- `SYSCALL_DEFINE3(32_sigaction, ...)` converts handler pointer, flags, and mask fields into `struct k_sigaction`.

## Control Flow
- `sys32_sigsuspend()` is a thin wrapper around the compat realtime implementation.
- `32_sigaction` copies a compat action from userspace, normalizes the handler pointer and mask, calls `do_sigaction()`, then copies the old action back in compat layout if requested.

## Dependencies
- Depends on generic compat signal support, `do_sigaction()`, and uaccess helpers.
- Shares policy with the main signal implementation through `signal-common.h`, but does not build frames itself.

## Integration Points
- Invoked from the compat syscall table for 32-bit tasks running under a kernel that supports compat execution.
- Feeds directly into the same signal action state used by native signal delivery in `signal.c`.

## Risks
- Pointer-width conversion for `sa_handler` is explicit; truncation or sign-extension mistakes would silently corrupt handlers.
- Only the low old-style signal mask word is populated, so correctness depends on the legacy ABI contract.

## Test/Build Signals
- Build signal is the `SYSCALL_DEFINE3(32_sigaction, ...)` symbol and compat include usage.
- Runtime validation is mainly syscall-level: compat `sigaction` set/get round-trips and successful `sigsuspend` blocking behavior.
