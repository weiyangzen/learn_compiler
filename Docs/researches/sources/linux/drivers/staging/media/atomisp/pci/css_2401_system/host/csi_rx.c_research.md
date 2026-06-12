# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/csi_rx.c

## Purpose
Defines per-instance CSI RX hardware capability tables for ISP2401.

## Important APIs/Data Structures
Provides constant arrays for short packet LUT entries, long packet LUT entries, frontend data-lane counts, and backend SID width.

## Control Flow
No dynamic control flow. The file initializes global constant data consumed by CSI RX host code.

## Dependencies
Depends on `system_global.h` and `csi_rx_global.h`.

## Integration Points
Feeds CSI RX local/private helpers that need instance-specific limits during configuration and state dumping.

## Risks
The constants encode hardware topology. A mismatch with platform ids can make loops too short or too long.

## Test/Build Signals
Build confirms array definitions match extern declarations. Runtime validation is successful CSI input operation on backend0/1/2 and frontend0/1/2.
