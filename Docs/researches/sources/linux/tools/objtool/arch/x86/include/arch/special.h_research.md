# Research: sources/linux/tools/objtool/arch/x86/include/arch/special.h

## Purpose

`special.h` defines x86 special-section record layouts for exception tables, jump labels, and alternatives. Generic special-section parsing uses these constants to decode x86 metadata emitted by the kernel build.

## Important APIs and Data Structures

- Exception records are 12 bytes with original, new, and type fields.
- Jump-label records are 16 bytes with original, new, and key fields.
- Alternative records are 12 bytes with original, replacement, feature, original length, and new length fields.
- The constants define byte offsets, not C structures.

## Control Flow

This header has no runtime control flow. It supplies layout constants to the generic special-section reader.

## Dependencies

The offsets must match x86 kernel assembly/C macros that emit `__ex_table`, `__jump_table`, and `.altinstructions` entries.

## Integration Points

`special_get_alts()` reads special sections using these constants and returns `struct special_alt` entries. `check.c` then attaches alternatives to instructions and validates all replacement paths. `arch/x86/special.c` adds nested alternative length normalization and feature-name formatting.

## Risks

Layout drift causes alternatives or exception handlers to be attached to the wrong instruction. The exception type offset is x86-specific; omitting or misplacing it can break exception-table alternative naming and control-flow modeling.

## Test and Build Signals

Signals include correct objtool parsing of x86 alternatives, jump labels, and exception tables, expected alternative disassembly names, and no special-section diagnostics for valid kernel objects.
