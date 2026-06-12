# Research: sources/linux/arch/x86/include/asm/insn.h

## Purpose
Defines the main x86 instruction-decoder data structures, prefix/modrm/sib bit helpers, and the stepwise decode API for parsing raw instruction bytes.

## Important APIs/Data Structures
- Exported or inline routines: `insn_init`, `insn_get_prefixes`, `insn_get_opcode`, `insn_get_modrm`, `insn_get_sib`, `insn_get_displacement`, `insn_get_immediate`, `insn_get_length`, `insn_decode`, `insn_rip_relative`, `X86_REX2_M`, `inat_is_xop_prefix` (plus 10 more in the file)
- Key data structures: structs `insn_field`, `insn`; enums `insn_mode`.
- Important macros/constants: `_ASM_X86_INSN_H`, `MAX_INSN_SIZE`, `X86_MODRM_MOD`, `X86_MODRM_REG`, `X86_MODRM_RM`, `X86_SIB_SCALE`, `X86_SIB_INDEX`, `X86_SIB_BASE`, `X86_REX2_M`, `X86_REX2_R`, `X86_REX2_X`, `X86_REX2_B` (plus 29 more in the file)

## Control Flow
Users initialize `struct insn` with `insn_init()`, then progressively or fully decode prefixes, opcode, ModRM, SIB, displacement, immediate, and length through the named helpers.

## Dependencies
- Direct includes: `<asm/byteorder.h>`, `<asm/inat.h> /* __ignore_sync_check__ */`.
- Build signal from the file itself: approximately 344 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
A foundational header for text patching, kprobes, alternatives, emulation, instruction evaluation, and disassembly-style introspection inside the kernel.

## Risks
Decode errors propagate widely because many subsystems trust the parsed `struct insn`. Edge cases around REX2/VEX/EVEX/XOP encoding are especially easy to mishandle.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
