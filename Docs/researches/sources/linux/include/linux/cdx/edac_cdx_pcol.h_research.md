# Research: sources/linux/include/linux/cdx/edac_cdx_pcol.h

## Purpose
Defines CDX MCDI protocol constants for EDAC DDR configuration queries.

## Important APIs/Data Structures
Important constants include `MC_CMD_EDAC_GET_DDR_CONFIG`, input controller-index offsets, output word length, and DDR configuration register offset/length macros.

## Control Flow
There is no executable control flow. EDAC or CDX code uses these constants to build and parse MCDI messages.

## Dependencies
Includes `linux/cdx/mcdi.h` for MCDI buffer and field helpers.

## Integration Points
Used by AMD/Xilinx CDX EDAC code to request DDR controller configuration from management firmware.

## Risks
Protocol offsets must match firmware. A typo in `MCDI_RPC_LONG_TIMEOU` elsewhere does not affect these constants but underscores the need to verify protocol names carefully.

## Test/Build Signals
Tests should validate generated MCDI request buffers and parsed DDR configuration responses against firmware documentation or traces.
