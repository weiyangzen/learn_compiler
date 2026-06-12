# Research: sources/linux/arch/loongarch/include/asm/orc_types.h

## Purpose
Defines the LoongArch-side contract for ORC unwind entry layout. The file comment highlights the orc_reg_* registers are base registers which are used to find other registers on the stack. orc_reg_prev_sp, also known as dwarf call frame address (cfa), is the address of the previous frame: the caller's sp before it called the current.

## Important APIs/Data Structures
- macros/constants: _ORC_TYPES_H, ORC_REG_UNDEFINED, ORC_REG_PREV_SP, ORC_REG_SP, ORC_REG_FP, ORC_REG_MAX, ORC_TYPE_UNDEFINED, ORC_TYPE_END_OF_STACK, ORC_TYPE_CALL, ORC_TYPE_REGS
- structs: orc_entry

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <linux/types.h>

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
