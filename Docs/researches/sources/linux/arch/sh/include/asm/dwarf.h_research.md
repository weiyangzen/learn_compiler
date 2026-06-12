# Research: sources/linux/arch/sh/include/asm/dwarf.h

## Purpose
Describes SH DWARF register numbers and unwinder-facing constants used by debugging, frame unwinding, and exception decoding.

## Important APIs/Data Structures
- Primary callable routines include `dwarf_free_frame`, `module_dwarf_cleanup`, `DW_CFA_opcode`, `DW_CFA_operand`, `dwarf_unwind_stack`, `module_dwarf_finalize`, `dwarf_unwinder_init`.
- Key data structures or typed layouts include `struct dwarf_cie`, `struct dwarf_fde`, `struct dwarf_frame`, `struct dwarf_reg`.
- Important macros and constants include `__ASM_SH_DWARF_H`, `DW_OP_addr`, `DW_OP_deref`, `DW_OP_const1u`, `DW_OP_const1s`, `DW_OP_const2u`, `DW_OP_const2s`, `DW_OP_const4u`, ....
- Direct include dependencies visible in the file are `<linux/compiler.h>`, `<linux/bug.h>`, `<linux/list.h>`, `<linux/module.h>`.

## Control Flow
- The file's executable flow is concentrated in `dwarf_free_frame`, `module_dwarf_cleanup`, `DW_CFA_opcode`, `DW_CFA_operand`, `dwarf_unwind_stack`, `module_dwarf_finalize`, ..., which are the main entry points other SH code reaches.
- Switch-based dispatch is present, so behavior changes by operand size, opcode, or configuration-selected operation type.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.
- The file mainly shapes runtime behavior indirectly by defining the register layouts, relocation values, or ABI constants that loaders, ptrace, and dump code obey.

## Dependencies
- Direct include dependencies are `<linux/compiler.h>`, `<linux/bug.h>`, `<linux/list.h>`, `<linux/module.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_DWARF_UNWINDER`.
- Cross-file linkage is visible through extern declarations like `dwarf_unwind_stack`, `dwarf_free_frame`, `module_dwarf_finalize`, `module_dwarf_cleanup`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- User ABI consumers such as loaders, ptrace, signal delivery, core dumps, or debuggers rely on this contract staying stable.

## Risks
- ABI drift here can break loaders, core dumps, ptrace tools, or FDPIC/vDSO assumptions for existing binaries.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `dwarf_free_frame`, `module_dwarf_cleanup`, `DW_CFA_opcode`, `DW_CFA_operand`, `dwarf_unwind_stack`, `module_dwarf_finalize`, ....
- ABI-facing confidence comes from successful exec, signal delivery, core dumps, ptrace, or module loading on SH binaries that exercise the contract.
- File shape signal: this header is 417 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
