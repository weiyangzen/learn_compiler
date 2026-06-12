# Research: sources/linux/include/linux/dma/mxs-dma.h

## Purpose
This header provides MXS DMA-specific PIO preparation flags and helper declaration for DMA engine clients.

## Important APIs/Data Structures
Control flags include `MXS_DMA_CTRL_WAIT4END` and `MXS_DMA_CTRL_WAIT4RDY`. `mxs_dmaengine_prep_pio()` prepares a PIO-style DMA transaction for a channel using a data buffer, word count, control flags, and DMA transaction flags.

## Control Flow
A client obtains a DMA channel and calls `mxs_dmaengine_prep_pio()` to build a descriptor for register/PIO-driven transfers, then submits it through normal DMA engine mechanisms.

## Dependencies
It depends on DMA engine descriptors, channels, and transaction flags.

## Integration Points
The helper integrates MXS-specific PIO command construction with generic DMA engine client workflows.

## Risks
Control flags must match peripheral readiness/end semantics. Buffer length and word count must align with what the MXS DMA controller expects.

## Test/Build Signals
Signals include MXS peripheral client builds, descriptor preparation success, transfer completion with WAIT4END/WAIT4RDY combinations, and DMA engine error handling.
