# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx6q.c

## Purpose
This file implements the i.MX6Q IOMUXC pinctrl platform driver. Its role is to publish the i.MX6Q pad list and SoC metadata to the common i.MX pinctrl core.

## Important APIs/data structures
- `enum imx6q_pads` assigns pin IDs for i.MX6Q pads, including reserved indices and functional pads across SD, EIM, NANDF, CSI, display, keypad, ENET, UART, and GPIO groups.
- `imx6q_pinctrl_pads[]` contains 216 `MXC_PIN()` descriptors.
- `imx6q_pinctrl_info` provides `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx6q-iomuxc-gpr"`.
- `imx6q_pinctrl_of_match[]` matches `"fsl,imx6q-iomuxc"`.
- `imx6q_pinctrl_probe()` passes the table to `imx_pinctrl_probe()`.

## Control flow
The driver is registered by `arch_initcall(imx6q_pinctrl_init)`. After the platform bus matches the IOMUXC node, the probe wrapper calls the common i.MX pinctrl probe with `imx6q_pinctrl_info`. Local code performs no per-pin operations directly.

## Dependencies
Dependencies are the kernel platform and pinctrl frameworks, MMIO support, OF match declarations, and `"pinctrl-imx.h"`. GPR-backed integration is advertised through `"fsl,imx6q-iomuxc-gpr"`.

## Integration points
The device tree compatible is `"fsl,imx6q-iomuxc"`, while the platform driver name is `"imx6q-pinctrl"`. Board pinctrl nodes depend on the pad numbering and names in this file matching the binding data consumed by the common core. `.suppress_bind_attrs = true` keeps binding managed by firmware description and boot order.

## Risks
The i.MX6Q pad table is similar in size to i.MX6DL but not interchangeable. Any enum/table drift can cause pin groups to program unrelated pins. GPR compatibility must remain aligned with the IOMUXC GPR syscon used by i.MX6Q-class DTS files. The file has minimal executable logic, so test effort should focus on data integrity and integration with common parsing.

## Test/build signals
Build success requires the common i.MX pinctrl header and core to accept the `imx_pinctrl_soc_info` fields used here. Runtime signals are successful probe of `"fsl,imx6q-iomuxc"` and correct muxing for representative SD, ENET, UART, and display/CSI pin groups.
