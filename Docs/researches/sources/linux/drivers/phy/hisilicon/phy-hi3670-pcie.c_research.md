# Research: sources/linux/drivers/phy/hisilicon/phy-hi3670-pcie.c

## Purpose
This built-in driver exposes the HiSilicon HI3670/Kirin970 PCIe PHY. It sequences PCIe power, clocks, PLL setup, eye-parameter overrides, PHY/controller resets, NoC power state, and cross-driver access to the PCIe controller APB regmap.

## Important APIs/Data Structures
`struct hi3670_pcie_phy` stores MMIO base, syscon regmaps (`crgctrl`, `sysctrl`, `pmctrl`), the APB regmap obtained from the PCIe controller, five clocks, and optional eye parameters. `hi3670_phy_ops` implements `.init`, `.power_on`, and `.power_off`. Helper groups manage APB PHY register updates, eye-parameter programming, FNPLL setup/control, reference-clock gating, output-enable/debounce control, all-clock control, pipe-clock polling, and NoC power requests.

## Control Flow
Probe resolves global syscon regmaps, gets clocks, maps the APB PHY base, reads optional `hisilicon,eye-diagram-param`, creates the PHY, and registers a simple provider. `.init` looks up the sibling `pcie` device and gets its named `kirin_pcie_apb` regmap, because the PHY depends on resources registered by the PCIe controller. Power-on enables host CMOS power, output-enable control, all required clocks, isolation and reset release, natural PHY configuration, FNPLL and reference clock gates, pulls PHY test powerdown low, deasserts controller PERST, waits for PIPE clock stability, applies eye parameters, and changes NoC power state. Power-off disables OE, gates PLL/reference clocks through `hi3670_pcie_allclk_ctrl(false)`, and drops CMOS power; it intentionally does not call the full clock disable helper due to a documented SError risk.

## Dependencies
The driver depends on Generic PHY, platform bus lookup, syscon/regmap, clock APIs, MMIO, and the sibling PCIe driver exposing a regmap named `kirin_pcie_apb`. It uses compatible string `hisilicon,hi970-pcie-phy` and is registered with `builtin_platform_driver`.

## Integration Points
The PCIe controller consumes the PHY through Generic PHY and must be probed enough to provide the APB regmap before PHY init. Device tree topology must have the PHY and a `pcie` child under the same parent. Optional eye parameters tune TX override registers.

## Risks
The dependency on a sibling platform device can fail or defer poorly if the PCIe controller is absent or not registered. `is_pipe_clk_stable()` returns true when the status bit clears, which depends on inverted hardware semantics. Power-on error cleanup disables only via `kirin_pcie_clk_ctrl(false)`, not all earlier power/isolation side effects. Power-off intentionally leaves some clocks enabled, so low-power behavior depends on a future clock driver fix.

## Test/Build Signals
Build signals are successful compilation under `CONFIG_PHY_HI3670_PCIE`. Runtime checks include successful sibling APB regmap discovery, PLL lock before timeout, PIPE clock stability, NoC power-state transition, and PCIe link training after `power_on()`. Logs for "wait for pll_lock timeout", "PIPE clk is not stable", or "Didn't find pcie device" indicate integration failure.
