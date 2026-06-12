# Research: sources/linux/arch/loongarch/include/asm/inst.h

## Purpose
Defines the LoongArch-side contract for instruction encoding helpers. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: INSN_NOP, INSN_BREAK, INSN_HVCL, ADDR_IMMMASK_LU52ID, ADDR_IMMMASK_LU32ID, ADDR_IMMMASK_LU12IW, ADDR_IMMMASK_ORI, ADDR_IMMMASK_ADDU16ID, ADDR_IMMSHIFT_LU52ID, ADDR_IMMSBIDX_LU52ID
- structs: reg0i15_format, reg0i26_format, reg1i20_format, reg1i21_format, reg2_format, reg2i5_format, reg2i6_format, reg2i12_format
- enums: reg0i15_op, reg0i26_op, reg1i20_op, reg1i21_op, reg2_op, reg2i5_op, reg2i6_op, reg2i12_op
- functions/hooks: is_imm_negative, is_break_ins, is_pc_ins, is_branch_ins, is_ra_save_ins, is_stack_alloc_ins, is_self_loop_ins, signed_imm_check, unsigned_imm_check, DEF_EMIT_REG2I16_FORMAT

## Control Flow
Control flow is mostly compile-time construction of instruction fields and CSR encodings. Runtime users feed immediates, registers, or bitfields into these helpers and then consume the generated machine words or register values elsewhere.

## Dependencies
- includes: <linux/bitops.h>, <linux/types.h>, <asm/asm.h>, <asm/ptrace.h>
- configuration toggles referenced directly: CONFIG_32BIT

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
Instruction encodings and patch sites are architecture-specific. A small constant or field error can turn a legitimate patch or trap into invalid control flow.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_32BIT. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
