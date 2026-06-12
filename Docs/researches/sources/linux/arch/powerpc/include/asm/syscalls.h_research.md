# Research: sources/linux/arch/powerpc/include/asm/syscalls.h

## Purpose
PowerPC system-call prototype collection for architecture-specific syscalls and ABI entry points. The header comment frames it as long long munging: The 32 bit ABI passes long longs in an odd even register pair High and low parts are swapped depending on endian mode,.

## Important APIs/Data Structures
Key callable entry points include `sys_ni_syscall`, `macro`, `sys_ppc64_personality`, `compat_sys_ppc64_personality`, `sys_swapcontext`, `sys_mmap`, `sys_mmap2`, `sys_switch_endian`. Important data structures or enums include `rtas_args`, `ucontext`, `sig_dbg_op`, `ucontext32`, `compat_rlimit`. Important compile-time constants/macros include `__ASM_POWERPC_SYSCALLS_H`, `merge_64`, `__SYSCALL_WITH_COMPAT`, `__SYSCALL`. Its direct include surface ties it to `linux/compiler.h`, `linux/linkage.h`, `linux/types.h`, `linux/compat.h`, `asm/syscall.h`, `asm/syscalls_32.h`. The practical API here is register-level syscall metadata: audit architecture values, wrapper macros, prototype declarations, and helpers that ptrace/audit/seccomp code use to reason about entries and exits.

## Control Flow
The header supports syscall control flow rather than owning it. Entry code populates registers, helpers from this layer decode or rewrite numbers and arguments, tracing/seccomp/audit inspect the architecture tags, and exit code uses the same contract to publish return values or restart state.

## Dependencies
Direct include dependencies are `linux/compiler.h`, `linux/linkage.h`, `linux/types.h`, `linux/compat.h`, `asm/syscall.h`, `asm/syscalls_32.h`, `asm/unistd.h`, `asm/ucontext.h`. Conditional compilation is visibly shaped by `CONFIG_PPC64`, `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, `CONFIG_COMPAT`, `CONFIG_PPC32`. These declarations depend on generated syscall-number headers, generic wrapper machinery, and the register/ptrace types that encode the PowerPC syscall ABI.

## Integration Points
The main integration points are entry/exit assembly, ptrace, seccomp, audit, syscall tracing, compat wrappers, and generated syscall tables that all depend on the same PowerPC numbering and register conventions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Syscall ABI mistakes can misroute compat tasks, break ptrace/seccomp decisions, or silently expose the wrong register values to tracing and audit subsystems.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC64`, `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, `CONFIG_COMPAT`, `CONFIG_PPC32`. Signals include correct syscall tracing output, seccomp/audit architecture tagging, compat task behavior, and successful build of generated syscall wrappers. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `sys_ni_syscall`, `macro`, `sys_ppc64_personality`, `compat_sys_ppc64_personality`.
