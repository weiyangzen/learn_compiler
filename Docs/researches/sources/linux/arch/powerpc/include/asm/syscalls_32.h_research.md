# Research: sources/linux/arch/powerpc/include/asm/syscalls_32.h

## Purpose
32-bit PowerPC syscall prototypes for compat or native PPC32-only entry points. The header comment frames it as Data types and macros for providing 32b PowerPC support These are here to support 32-bit syscalls on a 64-bit kernel glibc has 1024-bit signal masks, ours are 64-bit.

## Important APIs/Data Structures
Key callable entry points include `__attribute__`. Important data structures or enums include `pt_regs32`, `sigcontext32`, `mcontext32`, `ucontext32`. Important compile-time constants/macros include `_ASM_POWERPC_SYSCALLS_32_H`. Its direct include surface ties it to `linux/compat.h`, `asm/siginfo.h`, `asm/signal.h`. The practical API here is register-level syscall metadata: audit architecture values, wrapper macros, prototype declarations, and helpers that ptrace/audit/seccomp code use to reason about entries and exits.

## Control Flow
The header supports syscall control flow rather than owning it. Entry code populates registers, helpers from this layer decode or rewrite numbers and arguments, tracing/seccomp/audit inspect the architecture tags, and exit code uses the same contract to publish return values or restart state.

## Dependencies
Direct include dependencies are `linux/compat.h`, `asm/siginfo.h`, `asm/signal.h`. These declarations depend on generated syscall-number headers, generic wrapper machinery, and the register/ptrace types that encode the PowerPC syscall ABI.

## Integration Points
The main integration points are entry/exit assembly, ptrace, seccomp, audit, syscall tracing, compat wrappers, and generated syscall tables that all depend on the same PowerPC numbering and register conventions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Syscall ABI mistakes can misroute compat tasks, break ptrace/seccomp decisions, or silently expose the wrong register values to tracing and audit subsystems.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include correct syscall tracing output, seccomp/audit architecture tagging, compat task behavior, and successful build of generated syscall wrappers. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `__attribute__`.
