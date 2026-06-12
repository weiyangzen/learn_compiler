# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/hrt/rx_csi_defs.h

## Purpose
Defines CSI receiver frontend register offsets and lane/status bitfields for ISP2401.

## Important APIs/Data Structures
Contains frontend control/status register constants for lane state, sync, enable, reset, and other CSI RX frontend fields.

## Control Flow
No runtime flow. Constants are consumed by frontend register access and state dump helpers.

## Dependencies
Self-contained generated-style hardware definition header.

## Integration Points
Used by `csi_rx_private.h` to read frontend state and per-lane status.

## Risks
Wrong lane/register fields make diagnostics misleading and can break frontend setup if used for writes.

## Test/Build Signals
Build validates macro references. Runtime signs are correct lane state reporting and stable CSI synchronization.
