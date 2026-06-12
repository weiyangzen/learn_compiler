# Research: sources/linux/arch/m68k/include/asm/machines.h

## Purpose
Defines the machine-type encoding used in Sun IDPROM data and names the supported Sun3/Sun3x model IDs relevant to the m68k port.

## Important APIs/Data Structures
- Provides `struct Sun_Machine_Models`, architecture masks such as `SM_ARCH_MASK`, family IDs like `SM_SUN3` and `SM_SUN3X`, and per-model constants such as `SM_3_160` and `SM_3_80`.
- Sets `NUM_SUN_MACHINES` to the reduced table size used by the m68k Sun3 port.

## Control Flow
- No runtime logic here; consumers decode `id_machtype` fields by masking architecture and model nibbles.

## Dependencies
- Conceptually paired with IDPROM parsing in Sun platform code, noted in comments referencing `arch/m68k/sun3/idprom.c`.

## Integration Points
- Used by Sun3/Sun3x identification and model-reporting code after reading the IDPROM structure from `idprom.h`.

## Risks
- The header still carries sparc-origin naming and comments, which can mislead maintainers about scope.
- `NUM_SUN_MACHINES` must stay synchronized with the actual table implementation.

## Test/Build Signals
- Build signal is successful use by Sun3 identification code.
- Runtime validation includes correct mapping from IDPROM machine type bytes to reported Sun3/Sun3x model names.
