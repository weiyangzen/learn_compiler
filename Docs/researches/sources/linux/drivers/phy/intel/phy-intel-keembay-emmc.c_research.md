# Research: sources/linux/drivers/phy/intel/phy-intel-keembay-emmc.c

## Purpose
This driver controls the Intel Keem Bay eMMC PHY. It programs delay/tap settings, powers analog CALIO blocks, selects DLL operating frequency based on the eMMC clock, and polls calibration/DLL-ready status.

## Important APIs/Data Structures
`struct keembay_emmc_phy` stores a regmap over the eMMC/SD/SDIO configuration registers and an optional eMMC clock acquired during PHY init. `keembay_emmc_phy_ops` provides init, exit, power on, and power off. Frequency constants map eMMC clock MHz ranges to `SEL_FREQ` values.

## Control Flow
Probe maps the MMIO resource as a regmap, creates a Generic PHY, stores private data, and registers a simple provider. Init obtains optional `emmcclk` late to avoid circular dependency with the SDHCI clock provider. Power-on enables delay-chain TX clock and output tap delay, selects tap value 2, then calls `keembay_emmc_phy_power(true)`. That helper powers down CALIO/DLL, computes frequency selection from `clk_get_rate()`, powers up CALIO, polls `CAL_DONE`, programs DLL frequency, enables DLL, and polls `DLL_RDY` unless clock rate is zero. Power-off powers down CALIO/DLL.

## Dependencies
The driver depends on Generic PHY, regmap MMIO, clock APIs, polling helpers, and platform MMIO resources. It is selected by `PHY_INTEL_KEEMBAY_EMMC` and uses compatible string `intel,keembay-emmc-phy`.

## Integration Points
The SDHCI/eMMC controller consumes this PHY and supplies or registers the `emmcclk` used for frequency-dependent DLL setup. Device tree provides the PHY MMIO resource and phandle linkage.

## Risks
Clock acquisition is deferred to `.init`; if the consumer does not call init in the expected order, power-on may use an unset clock pointer. Rates above 175 MHz warn but still program a fallback frequency selection. DLL lock is skipped at zero rate, so later clock changes are not revalidated by this driver.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_INTEL_KEEMBAY_EMMC`. Runtime signals include successful late `emmcclk` acquisition, `CAL_DONE` within 50 us, `DLL_RDY` within 50 ms for nonzero clocks, and stable eMMC operation across clock-rate changes used by the controller.
