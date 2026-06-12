# Research: sources/linux/arch/arc/include/asm/dsp.h

## Purpose
Declares the ARC architecture interface built around `dsp_callee_regs`.

## Important APIs/Data Structures
- Data structures such as `struct dsp_callee_regs`: describe hardware state or architecture-owned metadata layouts.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_DSP_AGU_USERSPACE` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Configuration coupling: `CONFIG_ARC_DSP_AGU_USERSPACE`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `struct dsp_callee_regs`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_DSP_AGU_USERSPACE`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
