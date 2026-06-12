# Research: sources/linux/drivers/phy/hisilicon/phy-hisi-inno-usb2.c

## Purpose
This driver manages HiSilicon INNO USB2 PHY ports. It exposes two possible Generic PHY ports, controls PHY clocks and resets through syscon registers, and writes PHY test-interface values for per-port setup.

## Important APIs/Data Structures
`struct hisi_inno_phy_port` stores each PHY and port index. `struct hisi_inno_phy_priv` owns the device, syscon regmap, clock, and two ports. `hisi_inno_phy_ops` implements `.init` and `.exit`. `hisi_inno_phy_write_reg()` abstracts the different test register bit layouts for PHY type 0 and type 1.

## Control Flow
Probe gets the syscon regmap, optional/required clock, allocates up to `INNO_PHY_PORT_NUM` ports, creates a PHY for each child/index, and registers a provider. Init enables the PHY clock, waits for reference/test/PHY clock stability, calls `hisi_inno_phy_setup()` to release test reset and program test registers, and waits for reset completion. Exit asserts test reset or disables PHY clock/power according to the register layout and disables the clock.

## Dependencies
The driver depends on Generic PHY, syscon/regmap, clock APIs, OF provider registration, and delay helpers. It is selected by `PHY_HISI_INNO_USB2` and supports `hisilicon,inno-usb2-phy` style integration through the match table.

## Integration Points
USB host/controller drivers request individual PHY ports via the provider. The driver integrates with a shared syscon register block and uses port IDs to choose the correct test address/write-enable/clock/reset fields.

## Risks
The test-interface write sequence depends on precise bit toggling and fixed delays. The driver supports two port layouts but assumes only two ports. If device tree port indices or PHY types do not match hardware, writes may hit the wrong test address fields. Error unwinding after clock enable is limited.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_HISI_INNO_USB2`. Runtime signals include successful clock enable, no provider-registration failure, and stable USB2 attach at low/full/high speed. Debugging should focus on clock/reset timing if port init fails silently.
