# Research: sources/linux/include/linux/bcma/bcma_regs.h

## Purpose
This header defines common BCMA core wrapper and backplane register offsets, masks, reset/clock bits, IO control bits, and address-space constants shared by all BCMA core drivers.

## Important APIs/Data Structures
Important definitions include IO control/status offsets, reset control bits, clock control/status bits, interrupt mask/status registers, address match windows, core ID/revision fields, and common wrapper constants. It does not define major structures; it supplies symbolic register contracts.

## Control Flow
BCMA core lifecycle helpers read and write these wrapper registers to enable, disable, reset, clock, and inspect cores. Driver code combines these constants with bus read/write helpers from `bcma.h`.

## Dependencies
It is a low-level constants header and depends primarily on integer and bit-mask conventions used by BCMA code.

## Integration Points
Core enumeration, reset, clock mode switching, IRQ handling, address decoding, DMA translation, and all BCMA subdriver register access integrate with these constants.

## Risks
Risks include using common wrapper bits against a core with different wrapper semantics, incorrect mask/shift handling, and assuming register availability across revisions.

## Test/Build Signals
Signals include successful core enable/disable, stable interrupt status handling, correct address match discovery, and no regressions in BCMA device enumeration.
