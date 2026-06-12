# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/hrt/stream2mmio_defs.h

## Purpose
Defines Stream2MMIO register indices, command tokens, and status field constants for ISP2401.

## Important APIs/Data Structures
Includes command token definitions such as frame sync and packet-store commands, plus per-SID counter/FSM/status register constants.

## Control Flow
No executable flow. Constants are consumed by Stream2MMIO and IBUF controller code.

## Dependencies
Self-contained hardware definition header.

## Integration Points
Used by `isys_stream2mmio_private.h` and `ibuf_ctrl_global.h` for stream packet storage configuration and diagnostics.

## Risks
Incorrect token/register values can stall frame synchronization or write packet data to the wrong destination.

## Test/Build Signals
Build validates macro names. Runtime signal is successful packet store/sync behavior and expected Stream2MMIO counters.
