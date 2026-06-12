# Research: sources/linux/arch/x86/include/asm/orc_types.h

## Purpose
Defines the compact ORC unwind encoding used by the x86 in-kernel unwinder.

## Important APIs/Data Structures
- `ORC_REG_*` constants name the base registers used to reconstruct prior frames.
- `ORC_TYPE_*` constants classify unwind entry semantics such as call frames, register frames, and end-of-stack markers.
- `struct orc_entry` is the packed encoding of stack-pointer/base-pointer offsets, register selectors, frame type, and signal-frame flag.

## Control Flow
- The file is declarative, but the comments explain the unwinding model: each `orc_entry` tells the unwinder how to recover the previous SP/BP and, in some cases, entry registers.

## Dependencies
- Depends on generic types/compiler helpers and on `asm/byteorder.h` when building the C-visible structure.

## Integration Points
- Shared by objtool-generated ORC data, the built-in ORC unwinder, and x86 module unwind metadata.
- Module support is visible indirectly through `asm/module.h`, which stores `struct orc_entry *` arrays.

## Risks
- The packed bitfield layout is endianness-sensitive and must remain exactly aligned with objtool's encoding.
- Because ORC is a compact alternative to DWARF CFI, any semantic mismatch here breaks stack unwinding globally.

## Test/Build Signals
- The explanatory comments and the explicit little-/big-endian bitfield branches are the main build-format signals.
- Runtime validation comes from reliable ORC unwinding in stack traces and exception handling.
