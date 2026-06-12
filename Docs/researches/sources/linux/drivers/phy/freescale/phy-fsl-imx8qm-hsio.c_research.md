# Research: sources/linux/drivers/phy/freescale/phy-fsl-imx8qm-hsio.c

## Purpose
This driver manages the i.MX8QM/i.MX8QXP high-speed I/O PHY lanes used by PCIe and SATA. It creates one Generic PHY per available lane, maps lane indices to controller and PHY register windows, enables lane-specific clocks, selects HSIO topology, and drives reset, mode, speed, and PLL-lock sequencing.

## Important APIs/Data Structures
`struct imx_hsio_drvdata` records lane count differences between i.MX8QXP and i.MX8QM. `struct imx_hsio_lane` holds lane index, requested PHY type, controller index, offsets, clock bulk array, and Generic PHY. `struct imx_hsio_priv` owns shared regmaps (`phy`, `ctrl`, `misc`), raw base mapping for PMA status, configuration strings, lane array, mutex, and open count. `imx_hsio_ops` implements `.init`, `.exit`, `.power_on`, `.power_off`, `.set_mode`, and `.set_speed`.

## Control Flow
Probe reads `fsl,hsio-cfg` and `fsl,refclk-pad-mode`, maps the base plus named `phy`, `ctrl`, and `misc` resources as regmaps, creates lanes according to matched drvdata, and registers a custom xlate function. `imx_hsio_xlate()` fills per-lane `idx`, `phy_type`, and `ctrl_index` from the phandle arguments. `.init` derives lane mode, register offsets, and clock names from those arguments, gets five clocks, enables them, and waits for stabilization. `.power_on` applies shared pre-configuration once per open count, then dispatches to PCIe or SATA reset/power routines and polls the lane TX PLL lock bit. `.power_off` decrements open count and clears shared mux/reset bits when the last lane closes.

## Dependencies
The driver depends on Generic PHY, regmap MMIO, clk bulk APIs, OF phandle arguments, and PCIe type definitions for RC/EP submodes. It uses compatible strings `fsl,imx8qm-hsio` and `fsl,imx8qxp-hsio`.

## Integration Points
PCIe and SATA controller nodes refer to individual lanes with three phandle arguments: lane index, PHY type, and controller index. Device tree topology strings select combinations such as `pciea-pcieb-sata`, `pciea-x2-pcieb`, and `pciea-x2-sata`. Consumers call `phy_set_mode()` for PCIe/SATA mode and PCIe RC/EP submode, and `phy_set_speed()` toggles LTSSM enable.

## Risks
Lane attributes are filled in `xlate`, so using a PHY before phandle translation would leave type and controller fields unset. Open count rollback is missing if a power-on path fails after incrementing the count. Shared topology bits are selected based on string prefix comparisons, making malformed or unexpected device tree values fall back to default behavior only at probe. The SATA PMA status uses raw `readb()` on `priv->base + HSIO_REG48_PMA_STATUS`, so mapping assumptions must match hardware layout.

## Test/Build Signals
Build signals include successful regmap and clock bulk compilation plus access to `scoped_guard`. Runtime signals are clock enable success, no "HSIO_PM_REQ_CORE_RST is set" or "PHY calibration is timeout" messages, and PLL lock debug messages for active lanes. PCIe endpoint/root-port mode should update device-type bits, while SATA should complete PMA calibration.
