# Research: sources/linux/arch/s390/include/asm/syscall_wrapper.h

## Purpose

Adds s390-specific glue around the generic syscall-wrapper machinery so generated stubs match the architecture calling convention.

## Important APIs/Data Structures

- Key macros/constants: `_ASM_S390_SYSCALL_WRAPPER_H`, `SC_S390_REGS_TO_ARGS(x, ...)`, `SYSCALL_DEFINE0(sname)`, `COND_SYSCALL(name)`, `__S390_SYS_STUBx(x, fullname, name, ...)`, `__SYSCALL_DEFINEx(x, name, ...)`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It has no direct includes and therefore relies mainly on prior inclusion context or generic compiler-provided types/macros.

## Integration Points

This header is part of the s390 task-entry and execution model. Scheduler, signal, ptrace, and syscall code include it to agree on register state, task flags, and calling conventions.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 49 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
