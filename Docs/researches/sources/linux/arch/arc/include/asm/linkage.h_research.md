# Research: sources/linux/arch/arc/include/asm/linkage.h

## Purpose
Declares the ARC architecture interface built around `ASM_NL` and `__ALIGN`.

## Important APIs/Data Structures
- Macros/constants such as `ASM_NL`, `__ALIGN`, `__ALIGN_STR`, `ENTRY_CFI`, `END_CFI`, and `__arcfp_code`: compile-time contract exported by this header.
- Included headers `asm/dwarf.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_HAS_LL64`, `CONFIG_ARC_HAS_DCCM`, and `CONFIG_ARC_HAS_ICCM` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm/dwarf.h`.
- Configuration coupling: `CONFIG_ARC_HAS_LL64`, `CONFIG_ARC_HAS_DCCM`, and `CONFIG_ARC_HAS_ICCM`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `ASM_NL`, `__ALIGN`, and `__ALIGN_STR`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Export visibility: `name`.
- Compile-time variability is visible through `CONFIG_ARC_HAS_LL64`, `CONFIG_ARC_HAS_DCCM`, and `CONFIG_ARC_HAS_ICCM`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
