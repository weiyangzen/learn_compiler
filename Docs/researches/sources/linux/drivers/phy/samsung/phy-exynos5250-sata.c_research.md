# Research: sources/linux/drivers/phy/samsung/phy-exynos5250-sata.c

## Purpose
This file implements the Exynos5250 SATA SerDes/PHY provider. It powers the SATA PHY through PMU syscon, configures PHY reset/control registers, sends an I2C tuning command, and waits for PLL lock.

## Important APIs and Data Structures
`struct exynos_sata_phy` stores the generic PHY, control clock, MMIO base, PMU regmap, and I2C client. PHY operations are `exynos_sata_phy_init()`, `exynos_sata_phy_power_on()`, and `exynos_sata_phy_power_off()`. `wait_for_reg_status()` polls the SATA status register until the PLL lock bit matches the requested state.

## Control Flow
Probe maps registers, resolves `samsung,syscon-phandle`, finds the I2C client from `samsung,exynos-sataphy-i2c-phandle`, enables the `sata_phyctrl` clock, creates a generic PHY, and registers `of_phy_simple_xlate`. Init enables PMU power, sequences SATA resets, sets Gen3/high-speed/calibration bits, sends `{0x3a, 0x0b}` over I2C, toggles CMU reset, and waits for `PHSTATM_PLL_LOCKED`.

## Dependencies
The driver depends on generic PHY, regmap/syscon, platform MMIO, clocks, I2C, OF phandles, and jiffies-based timeout polling.

## Integration Points
The compatible is `samsung,exynos5250-sata-phy`. The SATA host consumes this PHY through generic PHY APIs and depends on the external I2C-programmed PHY component referenced by device tree.

## Risks
Probe defers if the I2C device is not ready and must release the device reference on later failures. `wait_for_reg_status()` busy-polls until timeout without sleeping. I2C tuning data and reset ordering are hardware-specific; wrong values can prevent PLL lock.

## Test and Build Signals
Build signal is `CONFIG_PHY_EXYNOS5250_SATA`. Runtime signals are successful clock enable, I2C send, PLL lock before timeout, SATA link negotiation at supported speeds, and clean PMU power-off.
