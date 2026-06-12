# Research: sources/linux/include/uapi/asm-generic/signal.h

## Purpose
This header defines generic Linux signal numbers, signal-set layout, `struct sigaction`, and `stack_t` for architectures using the generic UAPI. It forms the base signal ABI exposed to userspace.

## Important APIs and Data Structures
`_NSIG`, `_NSIG_BPW`, and `_NSIG_WORDS` define the signal-set bitmap capacity. Standard signal numbers from `SIGHUP` through `SIGSYS` are assigned, with aliases such as `SIGIOT`, `SIGPOLL`, and `SIGUNUSED`. `SIGRTMIN` starts at 32, while `SIGRTMAX` defaults to `_NSIG`.

In C mode the header defines `sigset_t` as an array of unsigned long words, `old_sigset_t` for legacy syscall declarations, `struct sigaction` with handler, flags, optional restorer, and mask fields, and `stack_t`/`struct sigaltstack` for alternate signal stacks. `MINSIGSTKSZ` and `SIGSTKSZ` provide default stack-size constants unless already defined.

## Control Flow
There is no runtime control flow. Compile-time conditionals exclude C declarations for assembly, include `asm-generic/signal-defs.h`, and mark `__ARCH_HAS_SA_RESTORER` when an architecture defines `SA_RESTORER`. `struct sigaction` is hidden from kernel-internal builds by `#ifndef __KERNEL__`.

## Dependencies
The file includes `linux/types.h` for `__BITS_PER_LONG`, `__kernel_size_t`, and user pointer annotations indirectly. It depends on `asm-generic/signal-defs.h` for handler typedefs and action flags.

## Integration Points
The types are used by `sigaction`, `rt_sigaction`, `sigprocmask`, `rt_sigprocmask`, `sigaltstack`, signal return frames, libc signal wrappers, and architecture entry/exit code. The signal numbers must align with kernel signal delivery, shell job-control expectations, and POSIX-visible behavior.

## Risks
Signal numbers and `sigset_t` layout are ABI-stable. Changing `_NSIG`, bitmap word layout, default stack sizes, or `struct sigaction` field order can break existing binaries. Real-time signal boundaries are especially visible to libc and applications. Architectures with a restorer trampoline must preserve their existing `SA_RESTORER` convention.

## Test and Build Signals
Build signals include architecture UAPI builds and libc header synchronization. Runtime signals include POSIX signal tests, job-control tests, alternate-stack tests, real-time queued signal tests, and compat tests that verify `sigset_t` and `struct sigaction` sizes.
