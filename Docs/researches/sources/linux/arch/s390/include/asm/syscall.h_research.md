# Research: sources/linux/arch/s390/include/asm/syscall.h

## Purpose

Defines the s390 syscall invocation ABI, register accessors, and helpers that bridge pt_regs state to generic syscall code.

## Important APIs/Data Structures

- Key macros/constants: `_ASM_SYSCALL_H`, `SYSCALL_FMT_0`, `SYSCALL_FMT_1`, `SYSCALL_FMT_2`, `SYSCALL_FMT_3`, `SYSCALL_FMT_4`, `SYSCALL_FMT_5`, `SYSCALL_FMT_6`, ....
- Direct dependencies pulled into the interface: `<uapi/linux/audit.h>`, `<linux/sched.h>`, `<linux/err.h>`, `<asm/ptrace.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<uapi/linux/audit.h>`, `<linux/sched.h>`, `<linux/err.h>`, `<asm/ptrace.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. The header also depends on the compiler accepting the embedded s390 inline-assembly constraints and on surrounding asm helper macros remaining consistent.

## Integration Points

This header is part of the s390 task-entry and execution model. Scheduler, signal, ptrace, and syscall code include it to agree on register state, task flags, and calling conventions.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 156 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
