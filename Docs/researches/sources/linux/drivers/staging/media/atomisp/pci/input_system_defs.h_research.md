# Research: sources/linux/drivers/staging/media/atomisp/pci/input_system_defs.h

## Purpose
This header defines top-level input-system register indexes, reset bits, stream monitor ports, and IRQ bit IDs.

## Important APIs/Data Structures
Macros identify CSI config offsets, multicast and mux GP registers, stream monitor registers, reset bits for capture FIFOs, multicast, capture/acquisition units, input-system controller, stream mux, CIO2AHB, wide bus, DMA, and IRQ bits for CSI and capture/acquisition errors.

## Control Flow
There is no executable flow. Input-system initialization and interrupt handling code uses these constants for register writes and status decoding.

## Dependencies
The file is a standalone set of hardware constants.

## Integration Points
It supports sensor input bring-up, stream monitor diagnostics, reset sequencing, and input-system IRQ routing for the atomisp PCI CSS input path.

## Risks
Reset-bit ordering is hardware-sensitive; incorrect masks can leave subblocks in reset or reset active units. IRQ bit drift can misclassify CSI receiver and capture timing errors.

## Test/Build Signals
Build only validates macro availability. Runtime signals include successful input-system reset/init, meaningful stream monitor output, and accurate IRQ diagnostics.
