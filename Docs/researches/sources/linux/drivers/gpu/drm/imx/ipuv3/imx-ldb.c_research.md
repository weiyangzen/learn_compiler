# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/imx-ldb.c

## Purpose
`imx-ldb.c` implements the i.MX LVDS Display Bridge driver for i.MX53/i.MX6 IPUv3 DRM. It configures LDB channel routing, split/dual-channel mode, LVDS data mapping, clock parents/rates, and bridge connector registration.

## Important APIs/Data Structures
`struct imx_ldb` stores the GPR regmap, two channels, LDB DI clocks, DI mux clocks and original parents, PLL clocks, cached `ldb_ctrl`, and optional i.MX6Q LVDS mux descriptors. `struct imx_ldb_channel` stores channel number, child node, downstream bridge, and bus format. Key functions include `imx_ldb_ch_set_bus_format()`, `imx_ldb_set_clock()`, encoder enable/disable/mode_set/atomic_check callbacks, `imx_ldb_register()`, `of_get_bus_format()`, `imx_ldb_bind()`, and `imx_ldb_probe()`.

## Control Flow
Probe obtains the `gpr` syscon, resets `IOMUXC_GPR2`, detects dual-channel mode, discovers up to four DI mux clocks and original parents, scans child channel nodes, resolves each downstream bridge or legacy bridge, and parses LVDS data mapping/width. Component bind registers an LVDS encoder per active channel. Atomic check translates LVDS output bus formats to IPU input bus formats and stores bus flags/sync pins in `imx_crtc_state`. Mode set validates clock range, sets serial and DI clocks, updates VSYNC polarity bits, and applies bus-format control bits. Enable selects DI routing and writes `IOMUXC_GPR2`; disable clears channel enable bits and restores the DI mux parent.

## Dependencies
The driver depends on common clock framework, regmap/syscon, i.MX6 GPR definitions, DRM bridge connector helpers, OF graph parsing, and `imx_drm_encoder_parse_of()`. It also uses legacy i.MX bridge helper support for older device-tree bindings.

## Integration Points
The LDB participates as a component in `imx-drm-core.c`. It propagates bus format and flags into `struct imx_crtc_state` for `ipuv3-crtc.c`. Its clock-parent switching directly affects the IPU DI clock source. The optional `lvds_mux` data for i.MX6Q programs GPR3 channel mux bits.

## Risks
Dual-channel enable calls `clk_set_parent()` twice on the same mux with different parents, which reflects existing code but is delicate. Clock limits are warnings rather than hard failures. Bus format can come from DT or downstream panel; invalid or missing `fsl,data-mapping`/`fsl,data-width` values prevent probe unless a bridge can later provide format. Disable must restore mux parents to avoid affecting other display paths.

## Test/Build Signals
Build requires `CONFIG_DRM_IMX_LDB`, `COMMON_CLK`, `MFD_SYSCON`, and DRM bridge helpers. Runtime signals include successful `imx-ldb` component bind, correct LVDS channel enable bits in `IOMUXC_GPR2`, correct SPWG/JEIDA/18-bit/24-bit output on panels, restored DI mux parents on disable, and split-channel operation when `fsl,dual-channel` is set.
