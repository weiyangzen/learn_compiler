# Research: sources/linux/drivers/staging/media/atomisp/pci/irq_controller_defs.h

## Purpose
This header defines register indexes and alignment for a generic HRT IRQ controller.

## Important APIs/Data Structures
Macros name edge, mask, status, clear, enable, edge-not-pulse, and streaming-output-enable register indexes, plus `_HRT_IRQ_CONTROLLER_REG_ALIGN` of 4 bytes.

## Control Flow
No implementation exists. Low-level IRQ controller code uses these indexes to program interrupt polarity, masks, status reads, clearing, and enablement.

## Dependencies
The file is self-contained.

## Integration Points
Input formatter, input selector, and CSS event/IRQ plumbing use this register map for hardware IRQ controllers.

## Risks
Incorrect register index use can leave interrupts masked, uncleared, or edge/level configured wrongly. Alignment must match the MMIO accessor stride.

## Test/Build Signals
Build checks macro availability. Runtime signals include reliable interrupt enable/clear/status behavior.
