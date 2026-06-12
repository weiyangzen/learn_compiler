# Research: sources/linux/arch/m68k/include/asm/hwtest.h

## Purpose
Declares helper routines for probing whether hardware registers exist and whether test writes succeed on m68k platforms.

## Important APIs/Data Structures
- Exports `hwreg_present(volatile void *regp)` and `hwreg_write(volatile void *regp, unsigned short val)`.

## Control Flow
- The header itself has no logic; callers use the declared helpers before enabling optional hardware blocks or dereferencing risky MMIO addresses.

## Dependencies
- Backed by `arch/m68k/mm/hwtest.c`, as documented in the file comment.

## Integration Points
- Useful to board support code, legacy device probing, and machine-specific init paths that need fault-tolerant MMIO detection.

## Risks
- Because the helpers are probing primitives, misuse can still disturb hardware state even when access faults are trapped safely.
- The lack of inline wrappers means semantics depend entirely on the implementation file.

## Test/Build Signals
- Build signal is link resolution against `hwtest.c`.
- Runtime validation should cover both present and absent register ranges to confirm fault handling and write detection.
