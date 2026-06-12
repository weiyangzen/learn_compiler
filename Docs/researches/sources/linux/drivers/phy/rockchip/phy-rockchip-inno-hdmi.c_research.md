# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-inno-hdmi.c

## Purpose

This driver controls Rockchip Innosilicon HDMI transmitter PHYs for RK3228 and RK3328. It exposes a generic PHY for TMDS power sequencing and registers a pixel-clock provider backed by the PHY pre-PLL.

## Important APIs/Data Structures

`struct inno_hdmi_phy` owns the device, PHY regmap, optional IRQ, generic PHY, `sysclk`, `refoclk`, `refpclk`, platform data, chip version, clock hardware, registered PHY clock, and cached pixel/TMDS clocks. `struct pre_pll_config`, `post_pll_config`, and `phy_config` tables encode supported pixel clocks, TMDS clocks, divider values, and analog output settings. `struct inno_hdmi_phy_drv_data` selects per-SoC power operations, clock operations, and PHY config tables.

The generic PHY operation table `inno_hdmi_phy_ops` implements `.power_on` and `.power_off`. The driver also implements `clk_ops` for RK3228 and RK3328 pre-PLL prepare, unprepare, recalc, determine-rate, and set-rate paths.

## Control Flow

Probe allocates state, selects platform data, maps MMIO as a regmap, gets and enables `sysclk` and `refpclk`, gets `refoclk`, registers cleanup, requests the optional RK3328 threaded IRQ, creates one PHY, sets bus width to 8, runs SoC-specific init, registers the PHY-generated clock, and registers a simple OF PHY provider.

`inno_hdmi_phy_power_on()` derives TMDS clock from cached pixel clock and PHY bus width, finds post-PLL and PHY analog configurations, calls the selected pre-PLL `set_rate()`, enables the registered PHY clock, then runs the SoC-specific power-on sequence. RK3228 and RK3328 power-on paths program post-PLL dividers and analog output registers, enable bandgap/TMDS drivers, wait for post-PLL lock, and delay for high TMDS rates. `power_off()` calls the SoC power-off hook, disables the registered clock, and clears cached TMDS clock.

The registered clock's `set_rate()` uses pre-PLL tables, powers down pre-PLL, writes dividers and optional fractional values, powers pre-PLL back up, waits for lock, and caches pixel/TMDS clocks.

## Dependencies

The driver depends on generic PHY, common clock provider APIs, platform device, OF, regmap MMIO, interrupts, nvmem for RK3328 CPU version, clocks, delays, and kernel math helpers. It matches `rockchip,rk3228-hdmi-phy` and `rockchip,rk3328-hdmi-phy`.

## Integration Points

The HDMI controller/display pipeline consumes both the PHY and the clock provider named by `clock-output-names` or default `pin_hd20_pclk`. The PHY's bus width affects TMDS clock derivation for color depth modes. RK3328 can use an interrupt to clear PHY events and briefly toggle `PDATA_EN`. RK3328 init optionally reads an nvmem `cpu-version` cell to choose chip-specific post-PLL config versions.

## Risks

Supported rates are table-driven; unlisted pixel/TMDS combinations fail `determine_rate()` or power-on config lookup. The clock `set_rate()` return value in `inno_hdmi_phy_power_on()` is not checked directly, so stale cached values could affect error visibility. High-rate handling has fixed 100 ms delays. IRQ behavior is RK3328-specific and assumes interrupt status registers can be cleared by writing back read values. NVMEM deferral can defer probe, while absent or unreadable CPU version silently keeps chip version 1.

## Test/Build Signals

Build requires `COMMON_CLK`, `HAS_IOMEM`, generic PHY, regmap, interrupt, nvmem, OF, and platform support. Runtime tests should cover clock provider registration, supported and unsupported pixel rates, 8-bit and wider bus-width TMDS calculations, pre-PLL and post-PLL lock polling, RK3328 IRQ handling, RK3228 and RK3328 power cycles, and high-TMDS modes above 340 MHz.
