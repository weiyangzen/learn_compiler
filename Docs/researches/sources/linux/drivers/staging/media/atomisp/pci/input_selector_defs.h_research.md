# Research: sources/linux/drivers/staging/media/atomisp/pci/input_selector_defs.h

## Purpose
This header defines register indexes, bit widths, reset bits, and IRQ bits for the input selector block.

## Important APIs/Data Structures
It defines selection/channel/format bit widths, GP register indexes for sync generator, SOF/EOF/SOL/EOL injection, PRBS, TPG, channel/format/data routing, reset bits, counter readbacks, and input-selector IRQ bit IDs.

## Control Flow
There is no implementation. Hardware access paths program these indexes to select input data sources and generate test or synthetic input timing.

## Dependencies
The file is self-contained and uses conditional macro definitions so platform headers may override bit widths.

## Integration Points
TPG/PRBS/FIFO test input paths and normal sensor routing code use these constants to program input-selector registers before stream start.

## Risks
The bit-width macros must match hardware field sizes. Incorrect register IDs can break test-pattern generation, PRBS input, or virtual-channel/format routing in ways that look like sensor failures.

## Test/Build Signals
Build validates macro availability. Runtime signals include working TPG/PRBS modes, correct SOF/EOF/SOL/EOL events, and input selector IRQs.
