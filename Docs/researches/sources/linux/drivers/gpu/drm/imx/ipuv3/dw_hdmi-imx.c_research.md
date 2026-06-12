# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/dw_hdmi-imx.c

## Purpose
`dw_hdmi-imx.c` adapts the shared Synopsys DW HDMI bridge to i.MX6 display integration. It supplies i.MX-specific PHY/MPLL/current tables, mode limits, GPR HDMI mux programming, and DRM encoder setup.

## Important APIs/Data Structures
`struct imx_hdmi` stores device, DW HDMI handle, bridge, and GPR regmap. `struct imx_hdmi_encoder` embeds a DRM encoder and links back to `imx_hdmi`. Static `dw_hdmi_plat_data` instances describe i.MX6Q and i.MX6DL HDMI hardware. Key callbacks are `dw_hdmi_imx_encoder_enable()`, `dw_hdmi_imx_atomic_check()`, `imx6q_hdmi_mode_valid()`, `imx6dl_hdmi_mode_valid()`, `dw_hdmi_imx_bind()`, `dw_hdmi_imx_probe()`, and `dw_hdmi_imx_remove()`.

## Control Flow
Probe allocates private state, obtains the `gpr` syscon regmap, probes the shared DW HDMI core with matched platform data, finds the bridge, and registers as an i.MX DRM component. Bind allocates a TMDS encoder, parses possible CRTCs from OF, adds encoder helper callbacks, and attaches the DW HDMI bridge. Encoder enable uses the active OF port id to program `IOMUXC_GPR3` HDMI mux bits. Atomic check populates `imx_crtc_state` with RGB888 bus format and DI sync pins 2/3.

## Dependencies
The file depends on `DRM_DW_HDMI`, regmap/syscon support, i.MX6 GPR definitions, DRM bridge/encoder helpers, and `imx_drm_encoder_parse_of()` from `imx-drm-core.c`. It uses OF compatible data to select i.MX6Q vs i.MX6DL platform data.

## Integration Points
The component framework binds this output into the `imx-drm` master. The encoder's bus-format state is consumed by `ipuv3-crtc.c` when programming DI/DC. The GPR mux selects which IPU DI feeds HDMI. The shared DW HDMI bridge supplies connector, EDID, and HDMI protocol behavior.

## Risks
Mode validation caps clocks at 216 MHz even though comments state hardware may support more; missing PHY setup data is the limiting factor. Active port id errors would program the wrong GPR mux. Probe manually removes DW HDMI and drops bridge references on failures, so unwind ordering matters.

## Test/Build Signals
Build requires DW HDMI headers and i.MX6 GPR definitions. Runtime signals include successful `dwhdmi-imx` probe, no `Unable to get gpr` or `Unable to find bridge` messages, valid HDMI modes between 13.5 MHz and 216 MHz, and correct display routing when the active OF port changes.
