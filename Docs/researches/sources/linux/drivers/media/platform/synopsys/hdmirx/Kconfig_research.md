# Research: sources/linux/drivers/media/platform/synopsys/hdmirx/Kconfig

## Purpose
This Kconfig file defines configuration switches for the Synopsys DesignWare HDMI Receiver driver and its optional default EDID loading behavior.

## Important APIs/Data Structures
`VIDEO_SYNOPSYS_HDMIRX` is a tristate option named "Synopsys DesignWare HDMI Receiver driver". It depends on Rockchip architecture support or compile testing and on `VIDEO_DEV`. It selects media-controller support, the V4L2 subdevice API, contiguous DMA videobuf2 support, CEC core support, and HDMI helpers.

`VIDEO_SYNOPSYS_HDMIRX_LOAD_DEFAULT_EDID` is a boolean child option that depends on the HDMI RX driver. It controls whether the runtime driver preloads a bundled default EDID.

## Control Flow
Kconfig selection controls whether the Makefile builds the `synopsys-hdmirx` module. If the default EDID option is enabled, the C driver conditionally calls the built-in EDID loading path through `IS_ENABLED(CONFIG_VIDEO_SYNOPSYS_HDMIRX_LOAD_DEFAULT_EDID)`.

## Dependencies
The driver is scoped to `ARCH_ROCKCHIP` or `COMPILE_TEST`, which matches the implementation's Rockchip RK3588 integration assumptions. Selected symbols pull in V4L2, media graph, vb2 DMA-contig, CEC, and HDMI infoframe/EDID support used by the implementation files.

## Integration Points
This Kconfig entry is sourced by the surrounding Synopsys media-platform Kconfig. The selected options align with the source files' use of video nodes, V4L2 controls/events, media controller entities, vb2 queues, CEC adapters, and HDMI infoframe parsing.

## Risks
The help text says "Synopsys HDMI HDMI RX Controller", which is a wording duplication but not functional. Enabling the default EDID option is documented as non-production-oriented and may expose generic Linux Foundation branding instead of product EDID data. Without that option, userspace must load EDID before the receiver is useful.

## Test/Build Signals
Build testing should verify `VIDEO_SYNOPSYS_HDMIRX=m` produces the module named `synopsys_hdmirx` as described. Configuration testing should cover both default-EDID enabled and disabled builds because the runtime probe path changes HPD/EDID behavior.
