# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-csi-phy.c

## Purpose
Programs the IPU7 ISYS CSI-2 DWC controller and CD-PHY/DPHY blocks for sensor capture. It handles controller reset, Data ID monitor configuration, D-PHY/C-PHY tuning tables, aggregation mode, PHY readiness polling, and powerdown reset.

## Important APIs/Data Structures
Static tables encode Mbps-dependent calibration values for DDLCAL, THS settle, lane clock division, CDR feedback capacitance, and deskew fine memory. Helper structures model table rows. Public APIs are `ipu7_isys_csi_phy_powerup()` and `ipu7_isys_csi_phy_powerdown()`.

## Control Flow
Powerup may remap 4-lane non-IPU7 port A into aggregation using ports A and B. It resets controller/PHY registers, programs lane controls and PHY mode, configures the CSI controller, obtains remote subdevice frame descriptors, assigns up to eight VC/data-type monitor slots, computes link Mbps from the CSI2 link frequency, writes common calibration registers, then applies D-PHY or C-PHY tuning. It releases reset/shutdown, polls PHY ready, removes forced lane controls, and repeats the PHY sequence for port B in aggregation mode. Powerdown resets the active port and aggregation partner when applicable.

## Dependencies
Uses bitmap, iopoll, V4L2/media frame descriptors, MIPI CSI-2 definitions, IPU7 bus/buttress/platform/CSI2 headers, and many DWC CSI2 register constants.

## Integration Points
Called by ISYS CSI2 stream power paths. Uses `ipu7_isys_csi2_get_link_freq()` from CSI2 code, remote sensor/subdevice frame descriptors, and buttress/platform register mappings. Stores port-0 REXT calibration in `isys->phy_rext_cal` for reuse by other ports.

## Risks
The global `data_ids` bitmap is never cleared in this file on powerdown, so repeated configurations may exhaust Data ID slots. `ipu7_isys_csi_ctrl_dids_config()` return value is ignored in powerup. Table lookup failures do not fail configuration for some tuning fields. Register programming differs by hardware generation, port, lane count, mode, and aggregation, making regressions likely.

## Test/Build Signals
Runtime signals include PHY ready polling success, DWC controller version logs, link frequency retrieval, no Data ID allocation failures, and successful capture from D-PHY/C-PHY sensors across lane counts and aggregation mode.
