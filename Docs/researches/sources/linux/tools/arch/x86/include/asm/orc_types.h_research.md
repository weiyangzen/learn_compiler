# Research: sources/linux/tools/arch/x86/include/asm/orc_types.h

## Purpose
`orc_types.h` defines the compact ORC unwind record format and register/type constants used by x86 stack unwinding metadata.

## Important APIs/Data Structures
- `ORC_REG_*` constants identify base registers used to recover previous stack or base-pointer values.
- `ORC_TYPE_*` constants classify unwind entries as undefined, end-of-stack, call, regs, or partial regs.
- `struct orc_entry` stores SP/BP offsets plus packed register selectors, entry type, and signal marker.

## Control Flow
There is no executable control flow. Compile-time endian conditionals order the bitfields inside `struct orc_entry` for little-endian and big-endian hosts.

## Dependencies
- Includes `linux/types.h` and `linux/compiler.h`.
- Non-assembler consumers include `asm/byteorder.h`.
- Uses `__packed` to pin the metadata layout.

## Integration Points
- ORC metadata producers and unwinders must agree on this struct layout.
- Objtool-like analysis can emit entries using these constants, and unwinding code can interpret them without DWARF parsing.
- The file is shared with tools so offline analysis uses the same ABI as kernel runtime unwind data.

## Risks
- Bitfield layout or packing changes can corrupt unwind tables.
- Adding registers or types must preserve existing numeric meanings.
- Endian conditionals are easy to break because metadata is tightly packed.

## Test/Build Signals
- Compile tests should verify both C and assembler inclusion paths.
- Size and layout assertions in consumers are valuable because `struct orc_entry` is metadata ABI.
- Unwinder tests should validate calls, interrupts/signals, entry code, and end-of-stack handling.
