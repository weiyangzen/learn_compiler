# Research: sources/linux/arch/arm64/include/asm/insn.h

## Purpose
Provides the main arm64 instruction-description and instruction-generation interface, including enums for operand classes and prototypes for encoding, decoding, and patching instructions.

## Important APIs/Data Structures
- Enums: `aarch64_insn_hint_cr_op`, `aarch64_insn_imm_type`, `aarch64_insn_register_type`, `aarch64_insn_register`, `aarch64_insn_special_register`, `aarch64_insn_system_register`, `aarch64_insn_variant`, `aarch64_insn_condition`, ....
- Functions and entry points: `aarch64_insn_is_steppable_hint`, `aarch64_insn_is_branch`, `aarch64_insn_is_branch_imm`, `aarch64_insn_is_adr_adrp`, `aarch64_insn_is_dsb`, `aarch64_insn_is_barrier`, `aarch64_insn_is_store_single`, `aarch64_insn_is_store_pair`, ....
- Important macros/constants: `__ASM_INSN_H`, `__AARCH64_INSN_FUNCS`, `A32_RN_OFFSET`, `A32_RT_OFFSET`, `A32_RT2_OFFSET`.

## Control Flow
The file models instruction flow at a higher level: classify instructions, decode immediates/registers, generate branches/load-store/atomic/system instructions, and patch offsets into existing encodings. It is the architecture toolkit used by code patching and instrumentation code rather than a single runtime algorithm.

## Dependencies
- Direct header dependencies: `<linux/build_bug.h>`, `<linux/types.h>`, `<asm/insn-def.h>`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Used by static keys, ftrace, alternatives, breakpoint/debug code, text patching, and other places that need to synthesize or inspect AArch64 instructions.

## Risks
Instruction encoding helpers can fail silently by generating the wrong opcode shape. That kind of bug usually manifests later as an invalid branch target or trap at runtime.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
