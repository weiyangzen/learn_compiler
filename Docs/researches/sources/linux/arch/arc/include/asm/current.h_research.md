# Research: sources/linux/arch/arc/include/asm/current.h

## Purpose
Defines how ARC retrieves the current task pointer.

## Important APIs/Data Structures
- Macros/constants such as `current`: compile-time contract exported by this header.
- Included headers `asm-generic/current.h`: upstream contracts this header extends or wraps.

## Control Flow
Compile-time selection is the key behavior: with `CONFIG_ARC_CURR_IN_REG`, the current task lives in the global register `gp`/`r25` as `curr_arc`; otherwise the header falls back to `<asm-generic/current.h>`. There is no runtime branch after compilation.

## Dependencies
- Header dependencies: `asm-generic/current.h`.
- Configuration coupling: `CONFIG_ARC_CURR_IN_REG`.

## Integration Points
The header feeds directly into the core kernel `current` abstraction and is also force-included by `arch/arc/Makefile` when the register-based model is enabled.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_CURR_IN_REG`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
