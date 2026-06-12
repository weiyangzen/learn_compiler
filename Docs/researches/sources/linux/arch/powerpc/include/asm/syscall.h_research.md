# Research: sources/linux/arch/powerpc/include/asm/syscall.h

## Purpose
Register-level syscall ABI helpers for decoding, rewriting, rolling back, and tracing PowerPC system calls. The header comment frames it as Access to user system call parameters and results See asm-generic/syscall.h for descriptions of what we must do here ftrace syscalls requires exporting the sys_call_table.

## Important APIs/Data Structures
Key callable entry points include `Copyright`, `long`, `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value`. Important data structures or enums include `pt_regs`. Important compile-time constants/macros include `_ASM_SYSCALL_H`. Its direct include surface ties it to `uapi/linux/audit.h`, `linux/sched.h`, `linux/thread_info.h`. The practical API here is register-level syscall metadata: audit architecture values, wrapper macros, prototype declarations, and helpers that ptrace/audit/seccomp code use to reason about entries and exits.

## Control Flow
The header supports syscall control flow rather than owning it. Entry code populates registers, helpers from this layer decode or rewrite numbers and arguments, tracing/seccomp/audit inspect the architecture tags, and exit code uses the same contract to publish return values or restart state.

## Dependencies
Direct include dependencies are `uapi/linux/audit.h`, `linux/sched.h`, `linux/thread_info.h`. Conditional compilation is visibly shaped by `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, `CONFIG_CPU_LITTLE_ENDIAN`. These declarations depend on generated syscall-number headers, generic wrapper machinery, and the register/ptrace types that encode the PowerPC syscall ABI.

## Integration Points
The main integration points are entry/exit assembly, ptrace, seccomp, audit, syscall tracing, compat wrappers, and generated syscall tables that all depend on the same PowerPC numbering and register conventions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Syscall ABI mistakes can misroute compat tasks, break ptrace/seccomp decisions, or silently expose the wrong register values to tracing and audit subsystems.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, `CONFIG_CPU_LITTLE_ENDIAN`. Signals include correct syscall tracing output, seccomp/audit architecture tagging, compat task behavior, and successful build of generated syscall wrappers. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `Copyright`, `long`, `syscall_get_nr`, `syscall_set_nr`.
