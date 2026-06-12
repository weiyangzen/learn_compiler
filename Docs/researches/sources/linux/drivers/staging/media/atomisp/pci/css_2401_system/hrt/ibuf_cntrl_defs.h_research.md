# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/hrt/ibuf_cntrl_defs.h

## Purpose
Defines ISP2401 IBUF controller register offsets, status fields, and command constants.

## Important APIs/Data Structures
Contains register indices for recalculation words, arbiters, per-process configuration/status, DMA sync, and controller FSM values used by IBUF controller state/config code.

## Control Flow
No executable flow; it is a register definition header.

## Dependencies
Self-contained, consumed by `ibuf_ctrl_global.h` and IBUF host code.

## Integration Points
IBUF controller configuration uses these constants to program buffer addresses, strides, DMA commands, and stream2mmio synchronization.

## Risks
Hardware definitions must match the silicon/firmware expectation. Off-by-one register indices can affect DMA routing and input buffering.

## Test/Build Signals
Build catches missing macro references. Runtime evidence is stable IBUF operation and expected state-dump FSM values.
