# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx6sl.c

## Purpose
This file registers the Freescale i.MX6SL pin controller. It supplies an i.MX6SL-specific pad descriptor table to the shared i.MX pinctrl core for device tree driven mux and pad configuration.

## Important APIs/data structures
- `enum imx6sl_pads` defines pad IDs for the i.MX6SL, preserving reserved slots and covering audio, SD, EPDC/LCD, CSI, keypad, UART, PWM, and GPIO-related pads.
- `imx6sl_pinctrl_pads[]` contains 169 `MXC_PIN()` descriptors.
- `imx6sl_pinctrl_info` sets `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx6sl-iomuxc-gpr"`.
- `imx6sl_pinctrl_of_match[]` matches `"fsl,imx6sl-iomuxc"`.
- `imx6sl_pinctrl_probe()` delegates to `imx_pinctrl_probe()`.

## Control flow
`imx6sl_pinctrl_init()` runs as an `arch_initcall` and registers a platform driver named `"imx6sl-pinctrl"`. Matching an `"fsl,imx6sl-iomuxc"` node invokes the probe wrapper, which hands `imx6sl_pinctrl_info` to the common i.MX core.

## Dependencies
The driver depends on platform-device registration, pinctrl core types, MMIO access support, OF match definitions, and the local i.MX pinctrl core header. Its GPR metadata depends on an `"fsl,imx6sl-iomuxc-gpr"` syscon provider when common code needs GPR access.

## Integration points
Board DTS files use `"fsl,imx6sl-iomuxc"` for the IOMUXC node and pin group encodings interpreted by the shared i.MX pinctrl implementation. The pad table is the local contract between those encodings and kernel pin IDs. Bind attributes are suppressed for fixed early boot binding.

## Risks
The main risk is static data correctness, especially because i.MX6SL has a different feature mix from other i.MX6 variants. Pad count and numbering must match the SoC manual and binding constants. A stale GPR compatible or missing GPR node can break features that rely on IOMUXC GPRs while simple mux settings may still appear to work.

## Test/build signals
Compile the file with the Freescale i.MX pinctrl core in an i.MX6SL-capable configuration. Runtime tests should confirm successful IOMUXC probe and application of pin states for SD, UART, audio, and display/EPDC-related pads.
