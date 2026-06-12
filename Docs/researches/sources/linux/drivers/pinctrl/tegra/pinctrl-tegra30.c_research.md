# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra30.c

## Purpose

This file is the Tegra30 SoC pin controller descriptor. It maps Tegra30 GPIO and fixed pins to pinctrl descriptors, defines pin groups and mux functions, encodes mux and drive register layouts, and registers a platform driver for `"nvidia,tegra30-pinmux"`. Runtime pinctrl behavior is delegated to the shared Tegra core.

## Important APIs/Data Structures

- `_GPIO()`, `NUM_GPIOS`, and `_PIN()` define the numerical split between GPIO-backed pins and non-GPIO pins such as 32 kHz input, power requests, JTAG, one-wire, power interrupt, reset, and test mode.
- `tegra30_pins[]` contains `struct pinctrl_pin_desc` entries for a broad Tegra30 peripheral surface: SDMMC, GMI, LCD, VI, ULPI, DAP, keyboard matrix, I2C, SPI, UART, HDMI/DDC/CRT, camera, PCIe, clock, and power pins.
- Per-pin arrays define single-pin groups used by mux descriptors. Drive arrays such as `drive_ao1_pins[]`, `drive_lcd2_pins[]`, and `drive_vi1_pins[]` aggregate related pins for drive-strength configuration.
- `enum tegra_mux` and `tegra30_functions[]` define the supported mux function names with the `FUNCTION()` macro.
- `PINGROUP(...)` produces muxable `struct tegra_pingroup` entries using bank-1 pinmux register offsets, mux alternatives, pull/tristate/input/open-drain bits, lock, ioreset, and unsupported drive fields.
- `DRV_PINGROUP(...)` produces bank-0 drive groups with high-speed mode, Schmitt, low-power mode, drive-down/up, slew-rate, and drive-type metadata.
- `tegra30_pinctrl` is the SoC-data object passed to the shared core. It advertises `gpio_compatible = "nvidia,tegra30-gpio"` and leaves `hsm_in_mux`, `schmitt_in_mux`, and `drvtype_in_mux` false because those controls are represented in drive groups rather than mux groups.

## Control Flow

`arch_initcall(tegra30_pinctrl_init)` registers the platform driver. The driver matches `"nvidia,tegra30-pinmux"` and calls `tegra30_pinctrl_probe()`, which delegates to `tegra_pinctrl_probe(pdev, &tegra30_pinctrl)`. The shared core then interprets `tegra30_pins[]`, `tegra30_functions[]`, and `tegra30_groups[]` to service pinctrl and pinmux requests.

The macro-expanded group table is the critical runtime map. Mux operations use `PINGROUP_REG()` offsets relative to `PINGROUP_REG_A`, while drive operations use `DRV_PINGROUP_REG()` offsets relative to `DRV_PINGROUP_REG_A`. Optional fields are represented as `-1`, so the shared core must branch on field availability.

## Dependencies

The file includes Linux init, OF, platform, and pinctrl headers plus `"pinctrl-tegra.h"`. It depends on shared Tegra structures, `tegra_pinctrl_probe()`, and platform-driver registration. It also relies on generic pinctrl descriptors and the platform bus's OF matching. GPIO cooperation is declared by `gpio_compatible`, with GPIO implementation outside this file.

## Integration Points

- Device-tree match: `"nvidia,tegra30-pinmux"`.
- GPIO companion: `"nvidia,tegra30-gpio"` in the SoC-data object.
- Pinctrl framework: exported pin names, group names, and function names are consumed by board DTS pinctrl states.
- Shared Tegra core: all register programming, state parsing, and pin configuration operations are driven by this file's static tables.
- Peripheral integration: group names directly correspond to Tegra30 interfaces such as SDMMC1/3/4, GMI, LCD, VI, ULPI, DAP, keyboard, SPI, UART, HDMI, DDC, PCIe, and clocks.

## Risks

- The file contains a very large static pin map; errors in GPIO numbering or group membership can surface only as board-level peripheral failures.
- Tegra30 separates mux and drive registers. Wrong `PINGROUP_REG_A` or `DRV_PINGROUP_REG_A` assumptions would offset every generated register field.
- Some controls, including high-speed mode, Schmitt, and drive type, are not in mux groups for this SoC; setting the SoC-data flags incorrectly would make the shared core program the wrong fields.
- Macro arguments are positional and dense. A swapped bit position can affect unrelated controls such as open-drain, ioreset, low-power mode, or slew-rate.
- Compile-time checks validate syntax but not electrical timing or signal integrity.

## Test/Build Signals

Expected build signals are clean compilation of the Tegra30 pinctrl object and successful platform-driver registration. Runtime signals include successful probe on a Tegra30 device tree, correct pinctrl debug output for pins/groups/functions, working GPIO range association with `"nvidia,tegra30-gpio"`, and successful application of representative mux and drive states for SDMMC, LCD, GMI, VI, keyboard, UART, SPI, I2C, DAP, ULPI, HDMI/DDC, and PCIe pins.
