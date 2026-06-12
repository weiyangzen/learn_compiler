# Research: sources/linux/arch/arc/include/asm/fpu.h

## Purpose
Declares the ARC architecture interface built around `arc_fpu`, `fpu_init_task`, and `fpu_save_restore`.

## Important APIs/Data Structures
- Data structures such as `struct arc_fpu`: describe hardware state or architecture-owned metadata layouts.
- Macros/constants such as `fpu_init_task` and `fpu_save_restore`: compile-time contract exported by this header.
- Included headers `asm/ptrace.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_FPU_SAVE_RESTORE` and `CONFIG_ISA_ARCOMPACT` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm/ptrace.h`.
- Configuration coupling: `CONFIG_ARC_FPU_SAVE_RESTORE` and `CONFIG_ISA_ARCOMPACT`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `struct arc_fpu`, `fpu_init_task`, and `fpu_save_restore`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_FPU_SAVE_RESTORE` and `CONFIG_ISA_ARCOMPACT`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
