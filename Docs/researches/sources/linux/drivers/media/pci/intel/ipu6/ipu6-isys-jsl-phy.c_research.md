# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-jsl-phy.c

## Purpose
This file implements the Jasper Lake/IPU6SE-style CSI2 PHY setup. It configures PHY baseband registers, CSI2 hub port configuration, receiver timing registers, and CSI RX control for lower-speed D-PHY operation.

## Important APIs/data structures
The public API is `ipu6_isys_jsl_phy_set_power()`. Static tables `csi2_port_cfg` and `phy_port_cfg` map lane counts and ports to CSI2 hub port configuration and baseband AFE settings. Internal helpers configure PHY registers by port, enable CSI RX controls, select port config, and write CSI timing values.

## Control flow
Power-off is a no-op. Power-on validates port and lane count, applies global PHY register overrides for the four baseband blocks, applies port/lane-specific AFE config, writes DPHY timer increment, writes clock/data lane timing values, writes the SIP port configuration for the selected lane count, and enables CSI RX control bits for SIP0/SIP1 ports.

## Dependencies
It depends on Linux bitfield/bits, device logging, I/O access, local IPU6 bus, ISYS, CSI2 timing header, and platform CSI2 register definitions. It relies on `isys->pdata->base` for ISYS registers and `isys->adev->isp->base` for PHY hub registers.

## Integration points
`ipu6-isys-csi2.c` calls this through the platform-selected `phy_set_power` callback. Timing values come from the CSI2 receiver calculation in the CSI2 subdevice file.

## Risks
The file comments say it only supports links below 1.5Gbps, but the function itself does not check link frequency. Unsupported lane counts return errors, and the static table only covers specific port/lane combinations. Power-down does not undo register programming, so higher layers must rely on CSI2 block disable and platform power management.

## Test/build signals
Build signals include successful compilation with IPU6SE CSI2 hub register macros. Runtime signals include successful stream start on supported ports/lane counts and correct CSI timing writes without invalid port/lane errors.
