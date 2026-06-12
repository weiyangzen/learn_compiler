# Research: sources/linux/drivers/mmc/host/sdhci-sprd.c

## Purpose
Spreadtrum/Unisoc R11 SDHCI platform driver. It provides custom register accessors, clock divider and PHY DLL control, voltage/pinctrl switching, HS400 enhanced strobe, SD high-speed tuning, hardware reset handling, software queue integration, regulators, and runtime PM.

## Important APIs/Data Structures
- `struct sdhci_sprd_host` stores version, SDIO/gate clocks, pinctrl states, base rate, saved SDHCI flags, and per-timing PHY delay values.
- `sdhci_sprd_ops` overrides register access, clock, power, min/max clock, UHS signaling, hardware reset, timeout count, write protect, and request completion.
- `sdhci_sprd_calc_div()`, `_sdhci_sprd_set_clock()`, and `sdhci_sprd_set_clock()` implement Spreadtrum clock programming and DLL enablement above 52 MHz.
- `sdhci_sprd_tuning()` scans delay phases and chooses the middle of the largest passing range.
- `sdhci_sprd_voltage_switch()` coordinates regulator voltage changes, pinctrl state selection, and CMD/DATA reset.
- `sdhci_sprd_probe()` performs host setup, MMCHSQ integration, regulator setup, SDHCI v4 mode, and host registration.

## Control Flow
Probe initializes the platform host with Spreadtrum quirks, installs custom MMC host ops, parses device-tree capabilities and PHY delay arrays, resolves pinctrl states, gets and enables `sdio`, `enable`, and optional `2x_enable` clocks, enables runtime PM, enters SDHCI v4 mode, masks UHS-I capabilities from hardware caps so DT can re-add them, gets regulators, sets up the host, initializes the MMC hardware software queue, and finally adds the host. Requests pass through `sdhci_sprd_check_auto_cmd23()` before generic SDHCI handling to disable Auto CMD23 when SDHCI 4.10 block-count semantics conflict with stuff bits. Runtime suspend/resume coordinates MMCHSQ, SDHCI runtime state, and clock gates.

## Dependencies
- Depends on `sdhci-pltfm.h`, `mmc_hsq.h`, OF, pinctrl, regulators, runtime PM, polling, and DMA mask APIs.
- Uses MMC core hooks for request, atomic request, voltage switch, HS400 enhanced strobe, and SD high-speed tuning.
- Requires device-tree compatible `sprd,sdhci-r11` and optional `sprd,phy-delay-*` arrays.

## Integration Points
- Integrates with generic SDHCI through `sdhci_sprd_pdata` and custom `sdhci_ops`.
- Integrates with MMC software queue through `mmc_hsq_init()`, `mmc_hsq_finalize_request()`, suspend, and resume.
- Regulator and pinctrl integration drive signal-voltage transitions without using the standard SDHCI voltage-switch mechanism.
- SDHCI v4 mode and 32-bit block-count quirk affect command setup in the core.

## Risks
- Custom accessors suppress writes to some standard registers and preserve a reserved reset bit; generic SDHCI changes must not bypass these assumptions.
- PHY delay arrays are device-tree supplied and timing-indexed; wrong values can break tuning or high-speed modes.
- The clock path enables DLL only on clock changes above 52 MHz and toggles delay inversion for low clocks, making sequencing important.
- Auto CMD23 flag restoration relies on saved `sprd_host->flags`.
- Optional `clk_2x_enable` can be an error pointer when absent; clock enable/disable paths must tolerate it as written.

## Test/Build Signals
- Build signals include SDHCI platform, MMC_HSQ, regulator, pinctrl, and PM configurations.
- Runtime tests should cover removable and non-removable cards, software-queue request completion, CMD23 stuff-bit requests on SDHCI 4.10, voltage switching, HS400 enhanced strobe, SD high-speed tuning, and runtime PM.
- DLL lock failure logs and "all tuning phase fail" messages are important diagnostics.
