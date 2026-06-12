# Research: sources/linux/arch/parisc/include/asm/shmparam.h

## Purpose
Defines shared-memory alignment and coloring constraints for PARISC SysV SHM mappings.

## Important APIs/Data Structures
Important macros/constants: `SHMLBA`, `SHM_COLOUR`.

## Control Flow
Compile-time constants only; shared-memory attach code consults them when placing mappings.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Used by MM/shared-memory code and user ABI paths for `shmat`.

## Risks
Bad values can create cache-aliasing issues or ABI-visible attach failures.

## Test/Build Signals
Signals are successful SysV SHM regression tests and stable shared-memory usage on alias-sensitive systems.
