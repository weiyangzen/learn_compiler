# Research: sources/linux/arch/arc/include/asm/dwarf.h

## Purpose
Declares the ARC architecture interface built around `CFI_STARTPROC` and `CFI_ENDPROC`.

## Important APIs/Data Structures
- Macros/constants such as `CFI_STARTPROC`, `CFI_ENDPROC`, `CFI_DEF_CFA`, `CFI_DEF_CFA_OFFSET`, `CFI_DEF_CFA_REGISTER`, and `CFI_OFFSET`: compile-time contract exported by this header.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- This file is mostly self-contained within the architecture subtree and depends mainly on the standard Alpha/ARC low-level environment.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `CFI_STARTPROC`, `CFI_ENDPROC`, and `CFI_DEF_CFA`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
