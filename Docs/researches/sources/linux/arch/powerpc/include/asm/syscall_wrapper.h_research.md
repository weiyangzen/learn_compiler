# Research: sources/linux/arch/powerpc/include/asm/syscall_wrapper.h

## Purpose
PowerPC adaptation layer over the generic syscall-wrapper machinery, including SCV and compat argument plumbing. The header comment frames it as syscall_wrapper.h - powerpc specific wrappers to syscall definitions Based on arch/{x86,arm64}/include/asm/syscall_wrapper.h.

## Important APIs/Data Structures
Key callable entry points include `__MAP`, `ALLOW_ERROR_INJECTION`, `__PROTECT`, `SYSCALL_METADATA`, `sys_ni_syscall`. Important data structures or enums include `pt_regs`. Important compile-time constants/macros include `__ASM_POWERPC_SYSCALL_WRAPPER_H`, `SC_POWERPC_REGS_TO_ARGS`, `__SYSCALL_DEFINEx`, `SYSCALL_DEFINE0`, `COND_SYSCALL`. The practical API here is register-level syscall metadata: audit architecture values, wrapper macros, prototype declarations, and helpers that ptrace/audit/seccomp code use to reason about entries and exits.

## Control Flow
The header supports syscall control flow rather than owning it. Entry code populates registers, helpers from this layer decode or rewrite numbers and arguments, tracing/seccomp/audit inspect the architecture tags, and exit code uses the same contract to publish return values or restart state.

## Dependencies
These declarations depend on generated syscall-number headers, generic wrapper machinery, and the register/ptrace types that encode the PowerPC syscall ABI.

## Integration Points
The main integration points are entry/exit assembly, ptrace, seccomp, audit, syscall tracing, compat wrappers, and generated syscall tables that all depend on the same PowerPC numbering and register conventions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Syscall ABI mistakes can misroute compat tasks, break ptrace/seccomp decisions, or silently expose the wrong register values to tracing and audit subsystems.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include correct syscall tracing output, seccomp/audit architecture tagging, compat task behavior, and successful build of generated syscall wrappers. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `__MAP`, `ALLOW_ERROR_INJECTION`, `__PROTECT`, `SYSCALL_METADATA`.
