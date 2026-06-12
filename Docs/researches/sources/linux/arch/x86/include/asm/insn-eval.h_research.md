# Research: sources/linux/arch/x86/include/asm/insn-eval.h

## Purpose
Declares helpers that evaluate decoded x86 instructions in the context of registers and addressing state, especially for MMIO decode/emulation and operand extraction.

## Important APIs/Data Structures
- Exported or inline routines: `pt_regs_offset`, `insn_has_rep_prefix`, `insn_get_addr_ref`, `insn_get_modrm_rm_off`, `insn_get_modrm_reg_off`, `insn_get_modrm_reg_ptr`, `insn_get_seg_base`, `insn_get_code_seg_params`, `insn_get_effective_ip`, `insn_decode_mmio`, `insn_is_nop`
- Key data structures: enums `insn_mmio_type`.
- Important macros/constants: `_ASM_X86_INSN_EVAL_H`, `INSN_CODE_SEG_ADDR_SZ`, `INSN_CODE_SEG_OPND_SZ`, `INSN_CODE_SEG_PARAMS`

## Control Flow
A caller first decodes an instruction, then uses these helpers to inspect REP prefixes, extract ModRM register or address references, derive segment defaults, and determine whether the instruction can be treated as a recognized MMIO access or NOP.

## Dependencies
- Direct includes: `<linux/compiler.h>`, `<linux/bug.h>`, `<linux/err.h>`, `<asm/ptrace.h>`.
- Build signal from the file itself: approximately 49 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by x86 MMIO emulation and decode logic that needs to turn a parsed instruction into an effective address, register reference, or classification result.

## Risks
Address-evaluation bugs are subtle because they depend on prefixes, segment bases, operand/address-size state, and live register values.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
