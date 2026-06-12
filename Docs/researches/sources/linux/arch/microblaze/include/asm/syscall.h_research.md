# Research: sources/linux/arch/microblaze/include/asm/syscall.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/syscall.h`. It acts as a contract consumed by C or assembly code in the same architecture area. The system call number is given by the user in R12

## Important APIs/Data Structures
Primary declared types: pt_regs. Declared entry points/helpers: BUG, do_syscall_trace_enter, do_syscall_trace_leave, syscall_get_arch. Macro surface: __ASM_MICROBLAZE_SYSCALL_H.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as BUG, do_syscall_trace_enter, do_syscall_trace_leave, syscall_get_arch. Compile-time flow is shaped by macros like __ASM_MICROBLAZE_SYSCALL_H, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <uapi/linux/audit.h>, #include <linux/kernel.h>, #include <linux/sched.h>, #include <asm/ptrace.h>. Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably BUG, do_syscall_trace_enter, do_syscall_trace_leave, syscall_get_arch.

## Risks
Interrupt and timer paths are concurrency-sensitive; mistakes can deadlock the platform, lose interrupts, skew timekeeping, or create hard-to-reproduce edge cases under load. Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
