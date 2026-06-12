# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-csi2.c

## Purpose
This file implements IPU6 ISYS CSI-2 receiver V4L2 subdevices. It handles supported media-bus formats, CSI timing calculation, stream enable/disable, receiver error registration/reporting, crop selection, frame-sync events, and remote CSI-2 frame descriptor lookup.

## Important APIs/data structures
Public APIs include `ipu6_isys_csi2_get_link_freq()`, `ipu6_isys_csi2_init()`, `ipu6_isys_csi2_cleanup()`, `ipu6_isys_csi2_sof_event_by_stream()`, `ipu6_isys_csi2_eof_event_by_stream()`, `ipu6_isys_register_errors()`, `ipu6_isys_csi2_error()`, and `ipu6_isys_csi2_get_remote_desc()`. Important local data includes `csi2_supported_codes[]`, `dphy_rx_errors[]`, V4L2 subdev ops, and `struct ipu6_isys_csi2_timing`.

## Control flow
Initialization wires an `ipu6_isys_csi2` into the shared ISYS subdev helper, sets the firmware stream source, supported formats, name, and registers the subdevice. Stream enable translates source-pad streams back to the sink, reads remote link frequency, computes receiver timing, powers/configures the CSI2 port and PHY, then enables the upstream sensor subdevice streams. Stream disable powers the CSI2/PHY down and disables upstream streams. The hardware set-stream path resets the port, opens hub driver/FW access for all ports, configures error IRQs and sync IRQs, enables CSI front-end/PPI2CSI, and delegates PHY power to `isys->phy_set_power`. Error paths accumulate IRQ status in `receiver_errors` and later log decoded receiver error names. Selection ops support vertical crop on source pads and adjust Bayer order when needed.

## Dependencies
It depends on Linux bitfield/bits, delays, I/O, V4L2/media-controller/subdev/event/control frameworks, local IPU6 bus, ISYS, ISYS subdev helpers, CSI2 header, and platform CSI2 registers.

## Integration points
This file sits between sensor subdevices and ISYS firmware stream handling. It calls platform-selected PHY power functions implemented by the JSL, DWC, or MCD PHY files. It publishes V4L2 events consumed by user space and extracts remote CSI2 virtual-channel/frame descriptors for stream routing.

## Risks
`ipu6_isys_csi2_enable_streams()` assumes a connected remote pad and valid link frequency; missing media links can fail late. PHY power-up happens before upstream sensor streaming is enabled, while disable powers down before disabling the remote stream, so sequencing must match hardware expectations. CSI error accumulation is a single bitmask and may coalesce repeated errors. Only vertical crop is supported, and non-Bayer formats force even top/height.

## Test/build signals
Build signals include successful compilation with V4L2 subdev state/routing APIs and platform register macros. Runtime signals include subdevice registration, valid media links, successful stream enable/disable, remote frame descriptor lookup, frame-sync events, and absence of ratelimited CSI2 error logs during capture.
