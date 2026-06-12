# Research: sources/linux/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_mipi_csi2_reg.h

## Purpose
This header defines A83T MIPI CSI-2 receiver register offsets, reset/init constants, interrupt status/mask bits, and CSI-2 lane/channel/data-type configuration fields.

## Important APIs/Data Structures
Macro groups cover version/control, packet count, reserved hardware-lock registers, interrupt status/mask registers, configuration flags, lane and channel counts, sync delay, unpacking, and VCDT mappings for channels 0-7.

## Control Flow
There is no executable flow. The macros are used during runtime resume initialization and stream-on configuration.

## Dependencies
Consumers depend on Linux bit helpers and the implementation's MIPI CSI-2 data type selection.

## Integration Points
The receiver file writes init constants, reset bits, config fields, and VCDT0 mapping. The D-PHY header shares the same register address space for D-PHY control/analog registers.

## Risks
The reserved register values are magic hardware contract values. Incorrect interrupt masks or VCDT packing can make capture unreliable or silently route packets away from the active channel.

## Test/Build Signals
Build checks macro syntax only. Runtime signals include version readback, stable capture without unsolicited interrupts, and correct data type/lane configuration observed through downstream capture.
