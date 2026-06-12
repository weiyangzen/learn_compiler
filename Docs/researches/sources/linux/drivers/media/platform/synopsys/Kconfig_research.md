# Research: sources/linux/drivers/media/platform/synopsys/Kconfig

## Purpose
This Kconfig groups Synopsys media platform drivers and defines `VIDEO_DW_MIPI_CSI2RX`, the DesignWare MIPI CSI-2 receiver bridge driver.

## Important APIs/Data Structures
It sources the HDMI RX subdriver Kconfig and defines a tristate CSI-2 receiver symbol. The CSI-2 receiver selects generic MIPI D-PHY helpers, media controller, V4L2 fwnode parsing, and V4L2 subdev API.

## Control Flow
Kconfig first evaluates the HDMI RX submenu, then presents the DesignWare CSI-2 RX option if Rockchip or compile-test, video, V4L2 platform, PM, and common-clock dependencies are satisfied.

## Dependencies
`VIDEO_DW_MIPI_CSI2RX` depends on `ARCH_ROCKCHIP || COMPILE_TEST`, `VIDEO_DEV`, `V4L_PLATFORM_DRIVERS`, `PM`, and `COMMON_CLK`.

## Integration Points
The DesignWare receiver is documented as a CSI-2 bridge with one input and one output port, intended to pass data to blocks such as Rockchip VICAP. The matching Makefile builds `dw-mipi-csi2rx.o` and descends into `hdmirx/`.

## Risks
The Synopsys directory mixes HDMI RX and CSI-2 RX Kconfig content, so changes must preserve both discovery paths. The CSI-2 symbol is Rockchip-gated despite being a Synopsys IP block, reflecting current integration scope.

## Test/Build Signals
Signals include Kconfig parsing of `hdmirx/Kconfig`, visibility of `VIDEO_DW_MIPI_CSI2RX` under dependencies, and successful compile of the DesignWare bridge when selected.
