# Research: sources/linux/arch/x86/include/asm/inst.h

## Purpose
Provides assembly-time macros for deriving x86 register numbers, register classes, REX prefixes, and ModRM bytes when old binutils cannot encode certain instructions directly.

## Important APIs/Data Structures
- Important macros/constants: `X86_ASM_INST_H`, `REG_NUM_INVALID`, `REG_TYPE_R32`, `REG_TYPE_R64`, `REG_TYPE_INVALID`

## Control Flow
Assembly expands macros such as `R32_NUM`, `R64_NUM`, `REG_TYPE`, `PFX_REX`, and `MODRM` to synthesize operand numbers and encoded instruction bytes.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 148 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by handwritten assembly or macro assemblers that need architecture-consistent register encoding without depending on newer assembler features.

## Risks
Any encoding mistake writes wrong instruction bytes while still assembling cleanly, which is especially dangerous in low-level entry or patching code.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
