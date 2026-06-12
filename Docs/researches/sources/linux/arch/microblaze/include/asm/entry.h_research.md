# Research: sources/linux/arch/microblaze/include/asm/entry.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/entry.h`. It acts as a contract consumed by C or assembly code in the same architecture area. Definitions used by low-level trap handlers

## Important APIs/Data Structures
Declared entry points/helpers: DECLARE_PER_CPU, do_notify_resume. Macro surface: _ASM_MICROBLAZE_ENTRY_H, PER_CPU.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as DECLARE_PER_CPU, do_notify_resume. Compile-time flow is shaped by macros like _ASM_MICROBLAZE_ENTRY_H, PER_CPU, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <asm/percpu.h>, #include <asm/ptrace.h>, #include <linux/linkage.h>. Externally provided symbols referenced here: extern asmlinkage void do_notify_resume(struct pt_regs *regs, int in_syscall). Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably DECLARE_PER_CPU, do_notify_resume.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
