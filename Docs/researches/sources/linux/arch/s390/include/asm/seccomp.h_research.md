# Research: sources/linux/arch/s390/include/asm/seccomp.h

## Purpose

Maps s390 native and compat syscall numbers into seccomp-visible constants and audit-architecture identifiers.

## Important APIs/Data Structures

- Key macros/constants: `_ASM_S390_SECCOMP_H`, `__NR_seccomp_read`, `__NR_seccomp_write`, `__NR_seccomp_exit`, `__NR_seccomp_sigreturn`, `__NR_seccomp_read_32`, `__NR_seccomp_write_32`, `__NR_seccomp_exit_32`, ....
- Direct dependencies pulled into the interface: `<linux/unistd.h>`, `<asm-generic/seccomp.h>`.

## Control Flow

The file is declarative. Including code consumes the constants and structure layouts directly, so the effective control flow is determined by the subsystems that interpret those fields rather than by logic in this header itself.

## Dependencies

It directly depends on `<linux/unistd.h>`, `<asm-generic/seccomp.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

This header is part of the s390 task-entry and execution model. Scheduler, signal, ptrace, and syscall code include it to agree on register state, task flags, and calling conventions.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 23 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
