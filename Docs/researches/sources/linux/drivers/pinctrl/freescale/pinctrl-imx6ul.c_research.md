# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx6ul.c

## Purpose
This file supports i.MX6UL-family pinctrl registration, including both the main IOMUXC pad block and the i.MX6ULL SNVS IOMUXC subset. It chooses the correct `imx_pinctrl_soc_info` from device tree match data.

## Important APIs/data structures
- `enum imx6ul_pads` defines main i.MX6UL pad IDs across SNVS tamper, JTAG, GPIO, UART, ENET, LCD, CSI, SD, NAND, and other pads.
- `imx6ul_pinctrl_pads[]` contains the main pad descriptors, and `imx6ull_snvs_pinctrl_pads[]` contains the smaller SNVS pad subset; together the file has 141 `MXC_PIN()` descriptors.
- `imx6ul_pinctrl_info` uses `.gpr_compatible = "fsl,imx6ul-iomuxc-gpr"`.
- `imx6ull_snvs_pinctrl_info` uses `.flags = ZERO_OFFSET_VALID`, reflecting the SNVS block's valid zero register offsets.
- `imx6ul_pinctrl_of_match[]` maps `"fsl,imx6ul-iomuxc"` and `"fsl,imx6ull-iomuxc-snvs"` to different SoC info structures.

## Control flow
`imx6ul_pinctrl_init()` registers the platform driver at `arch_initcall`. Probe calls `of_device_get_match_data(&pdev->dev)`, returns `-ENODEV` if no match data is present, and otherwise passes the selected SoC info to `imx_pinctrl_probe()`. This lets one driver instance support the main and SNVS-compatible nodes.

## Dependencies
The file depends on Linux OF APIs, platform device support, pinctrl types, MMIO/init support, and `"pinctrl-imx.h"`. The main controller has a GPR syscon dependency through `"fsl,imx6ul-iomuxc-gpr"`; the SNVS controller instead depends on the common core honoring `ZERO_OFFSET_VALID`.

## Integration points
The compatible strings are `"fsl,imx6ul-iomuxc"` for the main block and `"fsl,imx6ull-iomuxc-snvs"` for the low-power SNVS block. Both bind to the `"imx6ul-pinctrl"` platform driver but carry different match data. Device tree correctness is especially important because no fallback SoC info is used.

## Risks
Missing `.data` in any future OF match entry will make probe fail with `-ENODEV`. The two pad tables have different register-offset assumptions; using the main table for SNVS or vice versa would program invalid registers. The combined file also risks confusion between i.MX6UL and i.MX6ULL naming.

## Test/build signals
Build coverage should include OF match-data support and the common i.MX pinctrl core. Runtime validation should probe both compatible paths where hardware or DT coverage exists, checking that the main IOMUXC resolves its GPR provider and the SNVS controller accepts zero offsets.
