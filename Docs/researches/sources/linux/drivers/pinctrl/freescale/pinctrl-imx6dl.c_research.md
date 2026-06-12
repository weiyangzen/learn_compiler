# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx6dl.c

## Purpose
This file registers the i.MX6DL pin controller. It provides the i.MX6DL-specific pad inventory to the shared i.MX pinctrl core so board device trees can program IOMUXC mux and pad settings.

## Important APIs/data structures
- `enum imx6dl_pads` defines i.MX6DL pad numbers, with many reserved entries followed by CSI, SD, EIM, display, keypad, ENET, UART, GPIO, and other SoC pads.
- `imx6dl_pinctrl_pads[]` contains 216 `MXC_PIN()` descriptors.
- `imx6dl_pinctrl_info` sets `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx6q-iomuxc-gpr"`, sharing the GPR compatible name used by i.MX6Q-family IOMUXC GPR blocks.
- `imx6dl_pinctrl_of_match[]` matches `"fsl,imx6dl-iomuxc"`.
- `imx6dl_pinctrl_probe()` calls `imx_pinctrl_probe()`.

## Control flow
`imx6dl_pinctrl_init()` registers the platform driver at `arch_initcall`. The platform core matches the i.MX6DL IOMUXC node and calls the local probe. Probe immediately delegates to the common i.MX pinctrl core with the i.MX6DL SoC info.

## Dependencies
The driver uses Linux init, MMIO, platform, pinctrl, and OF match declarations, plus `"pinctrl-imx.h"`. It depends on the shared i.MX pinctrl implementation for parsing pin configuration tuples and performing register writes. The GPR metadata expects an `"fsl,imx6q-iomuxc-gpr"` provider where GPR-backed behavior is needed.

## Integration points
Device tree integration is through `"fsl,imx6dl-iomuxc"`. The common core uses the table names and pin numbers to validate pin groups and expose pins to the kernel pinctrl subsystem. The driver name is `"imx6dl-pinctrl"` and it suppresses manual bind attributes.

## Risks
i.MX6DL is close to i.MX6Q but has its own pad layout; copying assumptions between the two can introduce subtle pad-number mismatches. The shared `"fsl,imx6q-iomuxc-gpr"` compatible is intentional in this file, but it is also a point to verify when porting device trees. Large static tables have little runtime self-checking beyond core bounds checks.

## Test/build signals
Build coverage is compiling this driver with the Freescale i.MX pinctrl core for an i.MX6DL-capable kernel. Runtime signals include early driver registration, successful probe of `"fsl,imx6dl-iomuxc"`, and successful application of DTS pin groups for peripherals that differ from i.MX6Q.
