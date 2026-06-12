# Research: sources/linux/drivers/staging/media/atomisp/pci/input_formatter_subsystem_defs.h

## Purpose
This header defines register indexes and bit positions for the input formatter subsystem control registers and IRQ sources.

## Important APIs/Data Structures
Macros define input switch LUT registers, reset registers, channel/format register index, IRQ bit IDs for primary/secondary formatters and memory copy, and reset bits for formatter blocks.

## Control Flow
No local flow exists. Register access code uses these indexes to read/write general-purpose formatter registers and soft-reset fields.

## Dependencies
The header has no includes and only exposes constants.

## Integration Points
Input system setup and interrupt handling use these macros to configure routing, reset formatter units, and interpret formatter IRQs.

## Risks
Register index drift with hardware documentation causes writes to the wrong registers. The duplicated "order of input bits" comments for reset and slave reset fields can hide subtle differences.

## Test/Build Signals
Build only checks macro usage. Runtime signals include correct formatter reset, input switch LUT programming, and expected formatter IRQ delivery.
