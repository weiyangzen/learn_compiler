# Research: sources/linux/tools/arch/x86/include/asm/insn.h

## Purpose
`insn.h` defines the public data model and helper API for x86 instruction decoding in tools. It exposes staged decoding of prefixes, opcodes, ModRM, SIB, displacement, immediates, length, and special addressing properties.

## Important APIs/Data Structures
- `struct insn_field` stores a decoded value, byte representation, `got` state, and byte count.
- `struct insn` stores all decoded fields plus operand/address sizes, mode, source buffer bounds, and next-byte cursor.
- `MAX_INSN_SIZE` enforces the architectural 15-byte instruction limit.
- Macros decode ModRM, SIB, REX, REX2, VEX, EVEX, and XOP bit fields.
- Public functions include `insn_init()`, `insn_get_*()`, `insn_decode()`, and `insn_rip_relative()`.

## Control Flow
Callers initialize a `struct insn`, then either request fields lazily or call `insn_decode()` for a full decode. Inline helpers ensure prefixes are decoded before querying AVX/XOP/EVEX/REX2 state, and offset helpers compute field positions from accumulated byte counts.

## Dependencies
- Includes `asm/byteorder.h` for endian-safe field storage.
- Includes `inat.h` for instruction attributes and classification.
- Implemented by `sources/linux/tools/arch/x86/lib/insn.c`.

## Integration Points
- Used by x86 tooling that needs instruction length, field offsets, RIP-relative detection, or exception-masking instruction identification.
- Provides `insn_decode_kernel()` for kernel-mode decode using `INSN_MODE_KERN`.
- Shares attribute semantics with generated `inat` tables.

## Risks
- Endian handling in `struct insn_field` must preserve little-endian instruction bytes on non-little-endian hosts.
- Lazy decode means callers must use accessor functions before reading fields.
- New encoding forms need both bit extraction helpers and implementation support in `insn.c`.

## Test/Build Signals
- Build signal is successful compilation of decoder consumers with this header.
- Unit tests should validate offset helpers, prefix iteration, REX2/VEX/EVEX/XOP detection, and `insn_masking_exception()`.
- Cross-mode tests should cover 32-bit and 64-bit decode differences.
