# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-emmc.c

## Purpose

This driver exposes the RK3399 eMMC PHY through the generic PHY framework. It programs GRF-backed PHY control registers for drive strength, output tap delay, strobe pulldown, calibration, DLL frequency range, and power state.

## Important APIs/Data Structures

`struct rockchip_emmc_phy` holds the GRF register offset, regmap, optional `emmcclk`, drive impedance code, strobe pulldown flag, and output tap delay setting. The `ops` PHY table implements `.init`, `.exit`, `.power_on`, and `.power_off`.

The driver uses `HIWORD_UPDATE()` with `FIELD_PREP_WM16()` to update write-protected GRF fields. `rockchip_emmc_phy_power()` is the core power and calibration helper. `convert_drive_impedance_ohm()` translates device-tree ohm values to hardware codes.

## Control Flow

Probe requires a parent GRF syscon node, reads the child `reg` property as the eMMC PHY register offset, initializes defaults, applies optional `drive-impedance-ohm`, `rockchip,enable-strobe-pulldown`, and `rockchip,output-tapdelay-select`, creates one PHY, stores driver data, and registers a simple PHY provider.

`init()` obtains optional `emmcclk` lazily to avoid circular dependency with the SDHCI driver. `power_on()` writes drive impedance, enables and selects output tap delay, sets strobe pulldown, and calls `rockchip_emmc_phy_power()` to power up, wait for calibration done, select DLL frequency based on clock rate, enable DLL, and wait for DLL ready when the clock rate is nonzero. `power_off()` powers down analog blocks. `exit()` releases the optional clock.

## Dependencies

The driver depends on generic PHY, platform device, OF, syscon/regmap, optional clock APIs, polling macros, delays, and RK3399 GRF eMMC PHY layout. Kconfig requires `ARCH_ROCKCHIP && OF` and selects `GENERIC_PHY`.

## Integration Points

The eMMC host consumes this PHY via OF. Device tree supplies the GRF parent, compatible `rockchip,rk3399-emmc-phy`, `reg`, and optional tuning properties. The delayed clock acquisition expects the storage controller to create the `emmcclk` before PHY init.

## Risks

A missing or invalid `reg` property fails probe. Invalid drive impedance falls back to 50 ohm with a warning; invalid tap delay logs an error and keeps the default. DLL lock cannot be checked when clock rate is zero, so later clock enable issues may be missed. The calibration and DLL waits have fixed timeouts, and failures abort power-on.

## Test/Build Signals

Build requires generic PHY, regmap, syscon, OF, clock, and polling helpers. Runtime signals include successful GRF lookup, optional clock acquisition in `init()`, calibration done within 50 us, DLL ready within 50 ms for nonzero clock rates, and stable eMMC operation across speed modes. Tests should vary `drive-impedance-ohm`, tap delay, strobe pulldown, and clock rates around 50/100/150/200 MHz.
