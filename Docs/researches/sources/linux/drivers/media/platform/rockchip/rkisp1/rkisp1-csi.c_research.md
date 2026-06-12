# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-csi.c

## Purpose
This file implements the optional internal RKISP1 CSI-2 receiver subdevice. It links sensors to the CSI bridge, configures MIPI CSI-2 receiver registers and D-PHY timing, handles CSI errors, exposes subdev pad format operations, and registers/cleans up the CSI entity.

## Important APIs/data structures
Exported APIs are `rkisp1_csi_link_sensor()`, `rkisp1_csi_isr()`, `rkisp1_csi_register()`, `rkisp1_csi_unregister()`, `rkisp1_csi_init()`, and `rkisp1_csi_cleanup()`. Runtime state lives in `struct rkisp1_csi`, while sensor endpoint details come from `struct rkisp1_sensor_async`. Format programming uses `struct rkisp1_mbus_info`.

## Control flow
Sensor binding requires a pixel-rate control and creates a media link to the CSI sink pad. Stream-on discovers the unique upstream sensor, verifies CSI-2 bus type, reads the active sink format, configures receiver lanes/data type, derives D-PHY settings from pixel rate, powers on the PHY, enables CSI output, delays, then starts the sensor. Stream-off stops the sensor, disables MIPI interrupts/output, synchronizes IRQ, clears status, and powers off the PHY. The ISR acknowledges MIPI status, temporarily disables persistent DPHY errctrl interrupts, re-enables them after clean frame end, and increments debug error counters on other statuses.

## Dependencies
It depends on `rkisp1-common.h` and `rkisp1-csi.h`, V4L2 controls/fwnode/subdev APIs, and Linux PHY/MIPI-DPHY helpers.

## Integration points
`rkisp1-dev.c` initializes/registers CSI when the SoC feature flag is set and links CSI to ISP. `rkisp1-isp.c` detects the CSI subdev as the source and treats its bus type as CSI-2 DPHY.

## Risks
The local source includes a duplicated `v4l2_subdev_state_get_format()` line in mbus enumeration and duplicated bus-type assignment in notifier code outside this file. Runtime risks include missing sensor pixel-rate control, invalid lane count, persistent DPHY error interrupts, and source discovery failures in media graph setup.

## Test/build signals
Build should validate subdev op signatures and PHY API usage. Runtime tests should cover sensor link creation, lane counts 1-4, RAW/YUV mbus formats, stream start failure unwind, stream stop IRQ synchronization, and DPHY error interrupt suppression/re-enable.
