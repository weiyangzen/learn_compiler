# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/isys_irq_global.h

## Purpose
Defines input-system IRQ controller register indices and default values for ISP2401.

## Important APIs/Data Structures
Defines register indices for edge, mask, status, clear, enable, and level registers, plus default mask/clear/enable values of `0xFFFF`.

## Control Flow
No runtime flow. Values are used by IRQ private/public helpers.

## Dependencies
Self-contained constants, with id/base definitions supplied elsewhere.

## Integration Points
Used by `isys_irq.c` and `isys_irq_private.h`.

## Risks
Enabling/masking all low 16 bits may not be appropriate if future hardware assigns reserved bits differently.

## Test/Build Signals
Build validates macro references. Runtime signal is clean interrupt enable/clear behavior.
