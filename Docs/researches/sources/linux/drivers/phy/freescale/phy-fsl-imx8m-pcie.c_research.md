# Research: sources/linux/drivers/phy/freescale/phy-fsl-imx8m-pcie.c

## Purpose

This file implements the Freescale/NXP i.MX8M PCIe PHY driver for i.MX8MM and i.MX8MP variants. It controls PHY reference clock pad routing, resets, GPR bits, optional de-emphasis tuning, and PLL readiness polling through the generic PHY framework.

## Important APIs and Data Structures

- `enum imx8_pcie_phy_type` distinguishes `IMX8MM` and `IMX8MP`.
- `struct imx8_pcie_phy_drvdata` stores the IOMUXC GPR compatible string and variant.
- `struct imx8_pcie_phy` stores MMIO base, reference clock, PHY handle, IOMUXC GPR regmap, reset controls, refclk pad mode, optional de-emphasis values, CLKREQ policy, and match data.
- `imx8_pcie_phy_ops` implements `.init`, `.exit`, `.power_on`, and `.power_off`.
- OF match data maps `fsl,imx8mm-pcie-phy` and `fsl,imx8mp-pcie-phy` to variant data.

## Control Flow

Probe allocates state, gets match data, reads `fsl,refclk-pad-mode`, optional `fsl,tx-deemph-gen1`, optional `fsl,tx-deemph-gen2`, and `fsl,clkreq-unsupported`. It acquires the `ref` clock, finds the IOMUXC GPR syscon by compatible string, gets the `pciephy` reset, gets `perst` only for i.MX8MP, maps MMIO resource 0, creates the generic PHY, and registers a simple OF PHY provider.

`imx8_pcie_phy_init()` enables the reference clock. `imx8_pcie_phy_exit()` disables it.

`imx8_pcie_phy_power_on()` asserts the PHY reset, writes i.MX8MM de-emphasis registers if configured, programs refclk pad direction and source selection based on `refclk_pad_mode`, configures internal PLL/AUX pad registers when the PHY outputs or internally sources refclk, updates IOMUXC GPR bits for AUX enable, power, SSC disable, CLKREQ override, and refclk source, delays, deasserts PERST and PHY reset, asserts the common-block reset bit in GPR, and polls `IMX8MM_PCIE_PHY_CMN_REG075` until it equals `ANA_PLL_DONE`.

`imx8_pcie_phy_power_off()` asserts PHY reset and PERST.

## Dependencies

The driver depends on generic PHY, platform devices, OF, regmap/syscon, IOMUXC GPR definitions, reset controls, clocks, MMIO, and polling helpers. It includes `dt-bindings/phy/phy-imx8-pcie.h` for refclk pad mode constants.

Device tree must supply the compatible string, resource 0, `ref` clock, IOMUXC GPR syscon compatible, `pciephy` reset, and for i.MX8MP a `perst` reset.

## Integration Points

PCIe host/controller drivers consume this provider through generic PHY APIs. Board configuration is integrated through `fsl,refclk-pad-mode`, optional TX de-emphasis properties, and optional `fsl,clkreq-unsupported`.

The driver writes `IOMUXC_GPR14` fields to coordinate PCIe power, AUX, SSC, common reset, and refclk selection with the SoC-level glue registers.

## Risks

`perst` is only acquired for i.MX8MP, but `imx8_pcie_phy_power_on()` and `power_off()` call `reset_control_deassert/assert(imx8_phy->perst)` unconditionally. If the reset framework does not tolerate NULL reset controls in this path, i.MX8MM operation could fail; this is a key review point.

`fsl,refclk-pad-mode` defaults to zero if absent, so behavior depends on the binding value for zero. Invalid pad-mode values are not explicitly rejected.

PLL readiness polling requires the status register to equal `ANA_PLL_DONE`; unexpected additional status bits could cause timeout even if the PLL is functionally ready.

## Test and Build Signals

Build signal: `CONFIG_PHY_FSL_IMX8M_PCIE=y/m` compiles `phy-fsl-imx8m-pcie.o`.

Runtime success signals include successful `ref` clock acquisition, IOMUXC GPR lookup, reset acquisition, PHY provider registration, and successful PLL-ready polling during power-on. Hardware tests should cover i.MX8MM and i.MX8MP separately, all supported refclk pad modes, optional de-emphasis programming, CLKREQ unsupported boards, and power cycle/reinitialization through PCIe link retraining.
