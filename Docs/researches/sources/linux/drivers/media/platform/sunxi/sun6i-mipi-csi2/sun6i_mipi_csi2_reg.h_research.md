# Research: sources/linux/drivers/media/platform/sunxi/sun6i-mipi-csi2/sun6i_mipi_csi2_reg.h

## Purpose
This header defines the register map and bit fields for the Allwinner A31 MIPI CSI-2 receiver.

## Important APIs/Data Structures
Important macro groups include controller reset/enable/unpack bits, channel/lane configuration, virtual-channel/data-type mapping, packet counters, version register, per-channel interrupt bits, and channel register offset helpers.

## Control Flow
There is no executable flow. The macros encode the controller initialization and stream-on programming sequence in `sun6i_mipi_csi2.c`.

## Dependencies
Consumers depend on Linux bit macros and MIPI CSI-2 data type values selected by the implementation file.

## Integration Points
The implementation uses the control/config/VCDT/version/interrupt pending macros during stream-on. Future interrupt handling or diagnostics would use the per-channel interrupt and status register definitions already present here.

## Risks
Wrong lane-count or VCDT bit packing would route packets incorrectly. The clear mask is only `0xff`, while many interrupt bits are defined above bit 8; this reflects current limited clearing behavior and should be treated carefully if interrupt handling expands.

## Test/Build Signals
Build checks macro syntax only. Runtime signals include expected version readback and sensor data reaching the downstream CSI block with the programmed data type.
