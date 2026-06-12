# Research: sources/linux/tools/arch/x86/lib/insn.c

## Purpose
`insn.c` implements the staged x86 instruction decoder declared in `insn.h`. It decodes prefixes, opcodes, ModRM, SIB, displacement, immediates, instruction length, emulate prefixes, and RIP-relative addressing.

## Important APIs/Data Structures
- `insn_init()` initializes buffer bounds, mode, operand size, address size, and cursor state.
- `insn_get_prefixes()`, `insn_get_opcode()`, `insn_get_modrm()`, `insn_get_sib()`, `insn_get_displacement()`, `insn_get_immediate()`, and `insn_get_length()` lazily decode each field.
- `insn_decode()` performs a complete decode in 32-bit, 64-bit, or kernel-selected mode.
- `insn_rip_relative()` detects 64-bit RIP-relative ModRM addressing.
- Internal helpers safely read little-endian unaligned bytes and recognize Xen/KVM emulate prefixes.

## Control Flow
Decoding is sequential and lazy. Prefix decoding first consumes optional hypervisor emulate markers, legacy prefixes, REX/REX2, and VEX/EVEX/XOP prefixes while updating operand/address sizes. Opcode decoding uses `inat` attributes to follow escape, VEX, XOP, and REX2 map rules. ModRM decoding resolves opcode groups. SIB, displacement, and immediates are then consumed based on attributes and addressing mode. Length is computed from the final cursor, and complete decode rejects instructions longer than `MAX_INSN_SIZE`.

## Dependencies
- Includes Linux kernel/tool headers for string functions, unaligned access, errno, kconfig, `inat.h`, `insn.h`, and `emulate_prefix.h`.
- Relies on `inat.c` table lookup semantics for instruction grammar.
- Depends on x86 instruction encoding rules for ModRM/SIB, prefixes, and immediate sizes.

## Integration Points
- Used by tools needing instruction length and metadata, such as objtool-like analyzers, probes, or instruction patching support.
- Shares emulate-prefix definitions with virtualization code.
- Exposes errors as negative errno values such as `-ENODATA` and `-EINVAL`.

## Risks
- Bounds checks are central; any missed `validate_next()` path can overread instruction buffers.
- New x86 encodings require coordinated changes in `inat` tables, prefix logic, and immediate/displacement handling.
- Lazy state means externally mutating `struct insn` fields between accessors can corrupt results.
- Prefix edge cases, invalid 64-bit instructions, and EVEX scalable operand-size behavior are subtle.

## Test/Build Signals
- Build should compile `insn.c` with `inat.c` and generated `inat-tables.c`.
- Decoder tests should cover truncated buffers, maximum 15-byte instructions, repeated prefixes, REX/REX2, VEX2/VEX3/EVEX/XOP, groups, moffsets, second immediates, and RIP-relative forms.
- Fuzzing against an assembler/disassembler oracle is valuable for regression detection.
