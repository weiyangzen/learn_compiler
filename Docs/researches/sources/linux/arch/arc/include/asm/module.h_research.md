# Research: sources/linux/arch/arc/include/asm/module.h

## Purpose
Adds ARC-specific per-module metadata on top of the generic module loader structures.

## Important APIs/Data Structures
- Data structures such as `struct mod_arch_specific`: describe hardware state or architecture-owned metadata layouts.
- Included headers `asm-generic/module.h`: upstream contracts this header extends or wraps.

## Control Flow
The header only defines `struct mod_arch_specific`; if `CONFIG_ARC_DW2_UNWIND` is enabled the structure carries unwind metadata pointers and section indices, and it always stores the section-string table pointer. Compile-time conditionals decide the final layout.

## Dependencies
- Header dependencies: `asm-generic/module.h`.
- Configuration coupling: `CONFIG_ARC_DW2_UNWIND`.

## Integration Points
Consumed by the module loader and unwinding code so ARC modules can carry architecture-specific relocation or unwind bookkeeping.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_DW2_UNWIND`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
