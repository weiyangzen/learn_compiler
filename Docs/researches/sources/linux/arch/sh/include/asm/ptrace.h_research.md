# Research: sources/linux/arch/sh/include/asm/ptrace.h

## Purpose
Acts as the front door for SH ptrace register definitions and forwards to the 32-bit register layout.

## Important APIs/Data Structures
- Primary callable routines include `regs_query_register_offset`, `regs_query_register_name`, `instruction_pointer_set`, `user_stack_pointer_set`, `regs_within_kernel_stack`, `ptrace_triggered`.
- Key data structures or typed layouts include `struct pt_regs_offset`.
- Important macros and constants include `__ASM_SH_PTRACE_H`, `user_mode(regs)`, `kernel_stack_pointer(_regs)`, `arch_has_single_step()`, `REG_OFFSET_NAME(r)`, `REGS_OFFSET_NAME(num)`, `TREGS_OFFSET_NAME(num)`, `REG_OFFSET_END`, ....
- Direct include dependencies visible in the file are `<linux/stringify.h>`, `<linux/stddef.h>`, `<linux/thread_info.h>`, `<asm/addrspace.h>`, `<asm/page.h>`, `<uapi/asm/ptrace.h>`.

## Control Flow
- The file's executable flow is concentrated in `regs_query_register_offset`, `regs_query_register_name`, `instruction_pointer_set`, `user_stack_pointer_set`, `regs_within_kernel_stack`, `ptrace_triggered`, which are the main entry points other SH code reaches.
- The file mainly shapes runtime behavior indirectly by defining the register layouts, relocation values, or ABI constants that loaders, ptrace, and dump code obey.

## Dependencies
- Direct include dependencies are `<linux/stringify.h>`, `<linux/stddef.h>`, `<linux/thread_info.h>`, `<asm/addrspace.h>`, `<asm/page.h>`, `<uapi/asm/ptrace.h>`.
- Cross-file linkage is visible through extern declarations like `regs_query_register_offset`, `regs_query_register_name`, `ptrace_triggered`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- User ABI consumers such as loaders, ptrace, signal delivery, core dumps, or debuggers rely on this contract staying stable.

## Risks
- ABI drift here can break loaders, core dumps, ptrace tools, or FDPIC/vDSO assumptions for existing binaries.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `regs_query_register_offset`, `regs_query_register_name`, `instruction_pointer_set`, `user_stack_pointer_set`, `regs_within_kernel_stack`, `ptrace_triggered`.
- ABI-facing confidence comes from successful exec, signal delivery, core dumps, ptrace, or module loading on SH binaries that exercise the contract.
- File shape signal: this header is 139 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
