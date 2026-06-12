# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra194.c

## Purpose

This file provides the Tegra194 pinmux and pin-configuration database for the shared Tegra pinctrl core. It describes the main and always-on pin banks, including pin descriptors, mux functions, pin groups, drive groups, per-group I/O rail names, and platform-device match data.

## Important APIs/Data Structures

- `tegra194_pins` and `tegra194_aon_pins` enumerate the SoC pins as `struct pinctrl_pin_desc` entries. The main bank covers high-speed and peripheral pins; the AON bank covers CAN, SPI2, UART3, power, reset, I2C, and always-on system pins.
- `enum tegra_mux_dt` and `tegra194_functions` define the mux selector namespace. Compared with Tegra186, this table adds Tegra194-specific functions such as `slvs`, `igpu`, `pe3`, `pe4`, `pe5`, `qspi0`, `qspi1`, `mipi`, `dgpu`, and `sdmmc4`.
- `PIN_PINGROUP_ENTRY_*`, `DRV_PINGROUP_ENTRY_*`, and `PINGROUP` expand into `struct tegra_pingroup` rows that describe mux, pull, tristate, input, Schmitt, drive type, low-power, pre-emphasis, reset, reserved input, and drive-strength fields.
- `PINGROUP` carries an `io_rail` string argument, allowing each group to advertise its voltage rail such as `vddio_eqos`, `vddio_qspi`, `vddio_sdmmc1_hv`, `vddio_sdmmc3_hv`, `vddio_sdmmc4`, `vddio_uart`, `vddio_sys`, `vddio_ao`, and `vddio_ao_hv`.
- `tegra194_pinctrl` and `tegra194_pinctrl_aon` are the two `struct tegra_pinctrl_soc_data` objects. Both mark high-speed mode, Schmitt, drive type, and SFIO select bits as living in mux registers.

## Control Flow

- `tegra194_pinctrl_init()` registers the platform driver during `arch_initcall`.
- The platform driver's probe callback, `tegra194_pinctrl_probe()`, reads the matched `struct tegra_pinctrl_soc_data` pointer from the OF match table.
- Probe delegates to the shared `tegra_pinctrl_probe(pdev, soc)` helper. This file does not allocate custom runtime state or perform direct pin programming.
- The compatible string determines which static data set is used: `"nvidia,tegra194-pinmux"` selects `tegra194_pinctrl`, and `"nvidia,tegra194-pinmux-aon"` selects `tegra194_pinctrl_aon`.

## Dependencies

- Linux init, OF, platform-device, pinctrl, and pinmux headers provide the registration and descriptor types.
- `"pinctrl-tegra.h"` supplies the shared Tegra pinctrl core contracts, including `struct tegra_pingroup`, `struct tegra_pinctrl_soc_data`, and `tegra_pinctrl_probe`.
- The generated static tables depend on `PINCTRL_PIN`, `ARRAY_SIZE`, and locally defined pin arrays and macro initializers.
- The I/O rail strings are data dependencies for shared code or tooling that associates pin groups with voltage domains.

## Integration Points

- Device tree integration is through `"nvidia,tegra194-pinmux"` and `"nvidia,tegra194-pinmux-aon"`.
- Board pinctrl states refer to the group names and mux names defined here. Those states configure peripheral ownership for audio, QSPI, SDMMC, EQOS, PCIe, UART, SPI, I2C, display, USB, UFS, CAN, and power-management pins.
- Voltage-domain integration is richer than Tegra186 because every `PINGROUP` row includes an `io_rail` label.
- The main and AON banks share the same function table but expose separate pin lists, groups, and OF match entries, allowing independent register regions to bind to the same driver.

## Risks

- Register offsets and bit fields are dense and manually encoded. A single incorrect offset, bank, width, or sentinel can make a device-tree state program the wrong hardware field.
- `io_rail` strings must match the SoC voltage-domain model expected by the shared core and board descriptions; stale labels can produce misleading constraints or diagnostics.
- Function enum order and `tegra194_functions` order must remain identical. Any mismatch changes the meaning of numeric mux selectors for every `PINGROUP`.
- Some drive groups intentionally use `DRV_PINGROUP_ENTRY_N(no_entry)` even when matching pin groups exist. Treating those as omissions could create invalid drive-strength programming paths.
- Main and AON pin IDs are separate enum sequences in one translation unit. Reusing names or reordering entries can be risky because pin descriptors store numeric IDs.

## Test/Build Signals

- Build signal: successful compilation confirms the macro-expanded `struct tegra_pingroup` initializers match the shared Tegra structure layout, including the Tegra194 `io_rail` field usage.
- Probe signal: matching device-tree nodes should bind to the `tegra194-pinctrl` platform driver and select the correct main or AON data pointer.
- Runtime signal: applying representative pinctrl states should produce correct mux selections and pin-config fields for main-bank peripherals and always-on CAN, SPI2, power, reset, and I2C pins.
- Hardware validation signal: register dumps after applying known board pin states are the strongest check for offset and bit-position correctness, since static build checks cannot validate the SoC table values.
