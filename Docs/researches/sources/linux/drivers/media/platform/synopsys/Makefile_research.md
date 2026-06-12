# Research: sources/linux/drivers/media/platform/synopsys/Makefile

## Purpose
This Makefile descends into Synopsys HDMI RX support and conditionally builds the DesignWare MIPI CSI-2 receiver.

## Important APIs/Data Structures
It uses `obj-y += hdmirx/` to always visit the HDMI RX subdirectory and `obj-$(CONFIG_VIDEO_DW_MIPI_CSI2RX) += dw-mipi-csi2rx.o` to build the CSI-2 receiver.

## Control Flow
When Kbuild enters the Synopsys platform directory, it evaluates `hdmirx/` regardless of CSI-2 selection and compiles `dw-mipi-csi2rx.o` only when its Kconfig symbol is enabled.

## Dependencies
It depends on `sources/linux/drivers/media/platform/synopsys/hdmirx/` and `dw-mipi-csi2rx.c` existing, plus the Kconfig symbol defined in the paired Kconfig file.

## Integration Points
The Makefile is the build counterpart to `synopsys/Kconfig`, which sources HDMI RX configuration and defines the DesignWare CSI-2 RX option.

## Risks
The unconditional HDMI RX descent requires the subdirectory to remain present. The CSI-2 object name must stay aligned with the source file and Kconfig module help.

## Test/Build Signals
Build signals are successful traversal into `hdmirx/` and conditional compilation of `dw-mipi-csi2rx.o` when `CONFIG_VIDEO_DW_MIPI_CSI2RX` is enabled.
