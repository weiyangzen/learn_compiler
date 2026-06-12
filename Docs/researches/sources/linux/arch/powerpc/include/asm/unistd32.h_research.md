# Research: sources/linux/arch/powerpc/include/asm/unistd32.h

## Purpose
Simple include bridge that exposes the generated 32-bit PowerPC syscall numbers.

## Important APIs/Data Structures
Important compile-time constants/macros include `_ASM_POWERPC_UNISTD32_H_`. Its direct include surface ties it to `asm/unistd_32.h`. The practical API here is register-level syscall metadata: audit architecture values, wrapper macros, prototype declarations, and helpers that ptrace/audit/seccomp code use to reason about entries and exits.

## Control Flow
The header supports syscall control flow rather than owning it. Entry code populates registers, helpers from this layer decode or rewrite numbers and arguments, tracing/seccomp/audit inspect the architecture tags, and exit code uses the same contract to publish return values or restart state.

## Dependencies
Direct include dependencies are `asm/unistd_32.h`. These declarations depend on generated syscall-number headers, generic wrapper machinery, and the register/ptrace types that encode the PowerPC syscall ABI.

## Integration Points
The main integration points are entry/exit assembly, ptrace, seccomp, audit, syscall tracing, compat wrappers, and generated syscall tables that all depend on the same PowerPC numbering and register conventions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Syscall ABI mistakes can misroute compat tasks, break ptrace/seccomp decisions, or silently expose the wrong register values to tracing and audit subsystems.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include correct syscall tracing output, seccomp/audit architecture tagging, compat task behavior, and successful build of generated syscall wrappers. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
