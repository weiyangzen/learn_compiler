# Research: sources/linux/arch/s390/include/asm/stacktrace.h

## Purpose

Defines the stack-frame layouts and stack-walking metadata used for kernel, user, and vDSO backtraces on s390.

## Important APIs/Data Structures

- Primary data structures: `struct stack_frame_user`, `struct stack_frame_vdso_wrapper`, `struct stack_info`, `struct stack_frame`.
- Enumerations: `enum stack_type`.
- Key macros/constants: `_ASM_S390_STACKTRACE_H`, `current_frame_address()`, `CALL_FMT_0`, `CALL_FMT_1`, `CALL_FMT_2`, `CALL_FMT_3`, `CALL_FMT_4`, `CALL_FMT_5`, ....
- Direct dependencies pulled into the interface: `<linux/stacktrace.h>`, `<linux/uaccess.h>`, `<linux/ptrace.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/stacktrace.h>`, `<linux/uaccess.h>`, `<linux/ptrace.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. The header also depends on the compiler accepting the embedded s390 inline-assembly constraints and on surrounding asm helper macros remaining consistent.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 261 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
