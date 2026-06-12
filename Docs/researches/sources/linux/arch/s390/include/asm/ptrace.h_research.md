# Research: sources/linux/arch/s390/include/asm/ptrace.h

## Purpose

Describes s390 register state, PSW layout, PER support, and ptrace-facing helpers used to inspect and manipulate task context.

## Important APIs/Data Structures

- Primary data structures: `struct psw_bits`, `struct pt_regs`, `struct per_regs`, `struct per_event`, `struct per_struct_kernel`.
- Key macros/constants: `_S390_PTRACE_H`, `PIF_SYSCALL`, `PIF_PSW_ADDR_ADJUSTED`, `PIF_SYSCALL_RET_SET`, `PIF_GUEST_FAULT`, `PIF_FTRACE_FULL_REGS`, `_PIF_SYSCALL`, `_PIF_ADDR_PSW_ADJUSTED`, ....
- Callable helpers or declarations: `update_cr_regs`, `regs_query_register_offset`.
- Direct dependencies pulled into the interface: `<linux/bits.h>`, `<linux/typecheck.h>`, `<uapi/asm/ptrace.h>`, `<asm/thread_info.h>`, `<asm/tpi.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/bits.h>`, `<linux/typecheck.h>`, `<uapi/asm/ptrace.h>`, `<asm/thread_info.h>`, `<asm/tpi.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

This header is part of the s390 task-entry and execution model. Scheduler, signal, ptrace, and syscall code include it to agree on register state, task flags, and calling conventions.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 317 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
