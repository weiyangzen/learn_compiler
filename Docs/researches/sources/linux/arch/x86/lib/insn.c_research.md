# Research: sources/linux/arch/x86/lib/insn.c

## Purpose
Implements the core x86 instruction decoder that tokenizes prefixes, REX/VEX/XOP/EVEX state, opcodes, ModRM/SIB bytes, displacement, immediate fields, and total instruction length.

## Important APIs/Data Structures
- Public entry points are `insn_init()`, `insn_get_prefixes()`, `insn_get_opcode()`, `insn_get_modrm()`, `insn_rip_relative()`, `insn_get_sib()`, `insn_get_displacement()`, `insn_get_immediate()`, `insn_get_length()`, and `insn_decode()`.
- The decoder operates on `struct insn` and its subfields, using `inat` attribute lookups to determine what bytes to consume.
- Local helpers decode emulate prefixes, moffsets, immediate formats, and pointer immediates.

## Control Flow
- `insn_init()` seeds buffer bounds and default operand/address sizes.
- Decoding is incremental: prefixes first, then opcode and attribute resolution, then ModRM/group refinement, optional SIB, displacement, immediate, and finally total length.
- Prefix logic updates operand/address sizes, tracks the last legacy prefix, and handles REX/REX2 plus VEX/XOP/EVEX forms before opcode decoding.
- `insn_decode()` initializes based on kernel/user mode and succeeds only if all required fields were consumed consistently.

## Dependencies
- Includes kernel/string support, `asm/inat.h`, `asm/insn.h`, unaligned helpers, `asm/emulate_prefix.h`, and kconfig/errno support.
- Depends directly on attribute lookups provided by `inat.c`.

## Integration Points
- Foundational decoder layer used by `insn-eval.c` and any subsystem that needs x86 instruction parsing.
- Recognizes Xen/KVM emulate prefixes explicitly, tying the decoder to virtualization-specific instruction streams.

## Risks
- The decoder must remain synchronized with attribute-table semantics and every x86 prefix-family corner case.
- Incremental byte consumption and bounds checks are subtle; wrong `next_byte` advancement can cascade into bogus later fields.
- Support for newer encodings like REX2/EVEX increases the risk of regressions in legacy paths.

## Test/Build Signals
- Built when `CONFIG_INSTRUCTION_DECODER` is enabled.
- Decoder regressions surface broadly in emulation/probing code; compile success alone is insufficient without instruction decoding coverage.
