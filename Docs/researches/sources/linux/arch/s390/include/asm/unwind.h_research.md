# Research: sources/linux/arch/s390/include/asm/unwind.h

## Purpose

Defines the state carrier and step helpers for unwinding s390 kernel stacks, including ftrace and rethook awareness.

## Important APIs/Data Structures

- Primary data structures: `struct unwind_state`.
- Key macros/constants: `_ASM_S390_UNWIND_H`, `unwind_for_each_frame(state, task, regs, first_frame)`.
- Callable helpers or declarations: `unwind_next_frame`, `unwind_get_return_address`.
- Direct dependencies pulled into the interface: `<linux/sched.h>`, `<linux/ftrace.h>`, `<linux/rethook.h>`, `<linux/llist.h>`, `<asm/ptrace.h>`, `<asm/stacktrace.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/sched.h>`, `<linux/ftrace.h>`, `<linux/rethook.h>`, `<linux/llist.h>`, `<asm/ptrace.h>`, `<asm/stacktrace.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 98 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
