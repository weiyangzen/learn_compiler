# Research: sources/linux/arch/s390/include/asm/thread_info.h

## Purpose

Defines the small per-task/thread-info payload and the flags/TIF bits used by low-level s390 entry and exit code.

## Important APIs/Data Structures

- Primary data structures: `struct thread_info`.
- Key macros/constants: `_ASM_THREAD_INFO_H`, `THREAD_SIZE_ORDER`, `THREAD_SIZE_ORDER`, `BOOT_STACK_SIZE`, `THREAD_SIZE`, `STACK_INIT_OFFSET`, `INIT_THREAD_INFO(tsk)`, `arch_setup_new_exec`, ....
- Callable helpers or declarations: `arch_setup_new_exec`.
- Direct dependencies pulled into the interface: `<linux/bits.h>`, `<vdso/page.h>`, `<asm-generic/thread_info_tif.h>`.

## Control Flow

The file mainly declares call boundaries rather than implementing them. Callers include the header to obtain prototypes or small wrappers, then transfer control into out-of-line s390 subsystem code elsewhere.

## Dependencies

It directly depends on `<linux/bits.h>`, `<vdso/page.h>`, `<asm-generic/thread_info_tif.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

This header is part of the s390 task-entry and execution model. Scheduler, signal, ptrace, and syscall code include it to agree on register state, task flags, and calling conventions.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 84 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
