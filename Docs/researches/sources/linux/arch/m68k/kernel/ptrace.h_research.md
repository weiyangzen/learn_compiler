# Research: sources/linux/arch/m68k/kernel/ptrace.h

## Purpose
This header exposes the low-level syscall tracing hooks implemented by the m68k ptrace layer.

## Important APIs/data structures
It declares `asmlinkage int syscall_trace_enter(void);` and `asmlinkage void syscall_trace_leave(void);`.

## Control flow
The header itself has no logic. At runtime, entry/exit assembly or syscall glue calls these functions around system-call handling.

## Dependencies
It depends on `<linux/linkage.h>` for the architecture calling-convention annotation.

## Integration points
`ptrace.c` implements both hooks. Syscall entry code uses them to integrate ptrace and seccomp behavior into the m68k syscall path.

## Risks
Because this is part of the low-level syscall path, signature or calling-convention mismatches would affect every traced syscall and could corrupt return behavior.

## Test/build signals
Build success confirms symbol visibility. Runtime validation is proper syscall-stop behavior under ptrace and correct exit tracing after system calls complete.
