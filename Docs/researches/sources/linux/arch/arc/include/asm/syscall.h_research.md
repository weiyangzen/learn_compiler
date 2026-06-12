# Research: sources/linux/arch/arc/include/asm/syscall.h

## Purpose
Provides the ARC implementation of generic syscall introspection helpers used by tracing, seccomp, ptrace, and audit.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The helpers translate between the ARC syscall ABI and generic kernel expectations: syscall number in `r8`, arguments in descending scratch registers, return values in `r0`, and arch identity from ISA/endian config.

## Dependencies
- Includes: <uapi/linux/audit.h>, <linux/err.h>, <linux/sched.h>, <asm/unistd.h>, <asm/ptrace.h>		/* in_syscall() */

## Integration Points
Consumed by generic tracing/audit code and ARC ptrace logic. It relies directly on `pt_regs` semantics defined by ARC entry code.

## Risks
Argument ordering and syscall-number handling must match trap-entry code exactly. Any mismatch breaks ptrace or seccomp in ways that are hard to diagnose from user space.

## Test/Build Signals
Covered indirectly by ptrace, audit, seccomp, syscall tracepoints, and any users of `syscall_get_*` helpers.
