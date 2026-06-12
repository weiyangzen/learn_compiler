# Research: sources/linux/arch/arc/include/asm/pci.h

## Purpose
Declares the ARC architecture interface built around `PCIBIOS_MIN_IO` and `PCIBIOS_MIN_MEM`.

## Important APIs/Data Structures
- Macros/constants such as `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, and `pcibios_assign_all_busses`: compile-time contract exported by this header.
- Included headers `linux/ioport.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `linux/ioport.h`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, and `pcibios_assign_all_busses`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- The main build signal is successful inclusion of architecture headers such as `linux/ioport.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
