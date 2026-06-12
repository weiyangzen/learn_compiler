# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/dphy.h

## Purpose
This header defines the small DPHY control interface used by the RP1 CSI-2 block.

## Important APIs/data structures
`struct dphy_data` stores the logging device, MMIO base, configured DPHY rate in Mbps, maximum lanes from firmware/DT parsing, and active lanes chosen for the current source. The exported functions are `dphy_probe()`, `dphy_start()`, and `dphy_stop()`.

## Control flow
There is no executable flow in the header. `cfe.c` and `csi2.c` populate `struct dphy_data`; `dphy.c` implements the declared operations.

## Dependencies
It includes kernel I/O and type headers for `void __iomem`, `u32`, and `struct device` usage through kernel declarations. The header is local to the RP1 CFE module.

## Integration points
`struct csi2_device` embeds `struct dphy_data`, making the DPHY lifecycle part of CSI2 RX open/close. The max-lane and active-lane fields bridge fwnode endpoint parsing and hardware register programming.

## Risks
No validation is encoded in the structure itself; callers must ensure active lanes and rate are valid before `dphy_start()`. Any future DPHY variant state must be added here and initialized by the CFE probe path.

## Test/build signals
Successful build of `csi2.c` and `dphy.c` validates the interface. Runtime start/stop logs and stable CSI-2 capture validate that the fields are populated correctly.
