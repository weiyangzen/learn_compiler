# Research: sources/linux/arch/powerpc/include/uapi/asm/signal.h

## Purpose
Defines the PowerPC userspace ABI surface for this topic, exporting constants, structure layouts, or ioctl/syscall-facing contracts that user programs and libc must match exactly.

## Important APIs/Data Structures
- Key macros: _UAPI_ASM_POWERPC_SIGNAL_H, _NSIG, _NSIG_BPW, _NSIG_BPW, _NSIG_WORDS, SIGHUP, SIGINT, SIGQUIT
- Declared types: struct old_sigaction, struct sigaction, struct sig_dbg_op

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <linux/types.h>, #include <asm-generic/signal-defs.h>
- Notable compile-time symbols: _UAPI_ASM_POWERPC_SIGNAL_H, _NSIG, _NSIG_BPW, _NSIG_BPW, _NSIG_WORDS, SIGHUP, SIGINT, SIGQUIT, SIGILL, SIGTRAP

## Integration Points
This header integrates with the PowerPC userspace ABI, libc headers, syscall/ioctl consumers, and kernel code that copies or interprets the exported structures and constants. Direct includes: #include <linux/types.h>, #include <asm-generic/signal-defs.h>

## Risks
UAPI changes are compatibility sensitive: field reordering, constant changes, or size/alignment mistakes can break userspace even if the kernel still builds. The main risk is ABI drift between this header and the implementation that consumes it.

## Test/Build Signals
Build signals include successful header export and compilation of kernel/userspace consumers. Runtime signals depend on the associated syscalls, ioctls, or ABI structures behaving correctly in compatibility and native modes.
