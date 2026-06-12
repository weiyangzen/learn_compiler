# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra20.c

## Purpose

This file supplies the Tegra20 pinmux, pin-configuration, GPIO mapping, drive-strength group, and read-only clock-output mux description for the shared Tegra pinctrl core. It targets an older Tegra generation whose pin IDs are deliberately aligned with the Tegra20 GPIO driver's numbering for GPIO-capable pins.

## Important APIs/Data Structures

- GPIO-capable pins are defined with `_GPIO(offset)` from offsets 0 through `TEGRA_PIN_PBB7`; `NUM_GPIOS` is derived from that last GPIO pin. Non-GPIO pins use `_PIN(offset)` after the GPIO range.
- `tegra20_pins` is the `struct pinctrl_pin_desc` table for all GPIO and non-GPIO pins, including display, GMI, keyboard, ULPI, SDIO, DDR, JTAG, power, and clock pins.
- Numerous `static const unsigned ..._pins[]` arrays define mux groups, pull-only groups, and drive groups. Drive groups use names like `drive_ao1_pins`, `drive_sdmmc3_pins`, and `drive_gme_pins`.
- `enum tegra_mux` and `tegra20_functions` define the mux function namespace, including display, GMI, SDIO, SPI, UART, DAP, I2C, PWM, ULPI, clock, and reserved functions.
- `MUX_PG`, `PULL_PG`, `DRV_PG_EXT`, and `DRV_PG` build `struct tegra_pingroup` entries. Tegra20 separates mux/tristate/pull register banks from drive-strength registers and uses base-subtracted offsets from `TRISTATE_REG_A`, `PIN_MUX_CTL_REG_A`, `PULLUPDOWN_REG_A`, and `PINGROUP_REG_A`.
- `tegra20_pinctrl` is the single `struct tegra_pinctrl_soc_data` instance. It sets `.ngpios = NUM_GPIOS`, `.gpio_compatible = "nvidia,tegra20-gpio"`, and marks high-speed mode, Schmitt, and drive-type fields as not being in mux registers.

## Control Flow

- `tegra20_pinctrl_init()` registers `tegra20_pinctrl_driver` at `arch_initcall`.
- `tegra20_pinctrl_probe()` first calls `tegra_pinctrl_probe(pdev, &tegra20_pinctrl)`. If that shared probe fails, the error is returned immediately.
- After a successful pinctrl probe, `tegra20_pinctrl_register_clock_muxes(pdev)` obtains `struct tegra_pmx` with `platform_get_drvdata(pdev)` and registers three read-only clock muxes: `cdev1_mux`, `cdev2_mux`, and `csus_mux`.
- The clock muxes read selector fields from `pmx->regs[1] + 0x8` at bit positions 2, 4, and 6, using parent-name arrays that mirror the corresponding pinmux function choices.

## Dependencies

- Linux clock-provider support is required for `clk_register_mux`; this is the major dependency not present in the newer Tegra186 and Tegra194 data-only files.
- Platform and OF matching support binds the single compatible string `"nvidia,tegra20-pinmux"`.
- Generic pinctrl/pinmux headers provide `PINCTRL_PIN` and pin controller data types.
- `"pinctrl-tegra.h"` supplies `struct tegra_pingroup`, `struct tegra_pinctrl_soc_data`, `struct tegra_pmx`, and `tegra_pinctrl_probe`.
- The GPIO integration depends on the local numeric contract that `_GPIO(offset)` pin IDs match the Tegra20 GPIO driver's pin numbering.

## Integration Points

- Device tree selects this driver data with `"nvidia,tegra20-pinmux"`.
- GPIO integration is explicit through `ngpios` and `gpio_compatible`, allowing the shared Tegra pinctrl code to relate pin IDs to the Tegra20 GPIO controller.
- Board pinctrl states use group names from `tegra20_groups` and functions from `tegra20_functions` to configure display, SDIO, GMI, UART, SPI, I2C, DAP/audio, ULPI, keyboard, and power pins.
- The clock framework sees read-only muxes for `cdev1_mux`, `cdev2_mux`, and `csus_mux`, integrating pinmux selector bits with clock consumers that need to inspect those output-clock choices.

## Risks

- GPIO numbering is a hard contract. Reordering or renumbering `_GPIO` definitions would break GPIO-to-pin mapping even if the file still compiles.
- Register offsets in `MUX_PG`, `PULL_PG`, and `DRV_PG_EXT` are transformed by subtracting base constants. Incorrect base constants or raw offsets would shift every generated access in that bank.
- Some mux groups have no pull-up/down register and encode `-1` for pull fields. Shared code must preserve those sentinels and avoid programming absent fields.
- Drive groups aggregate multiple pins under one drive register, so mistakes in a `drive_*_pins` array can make a pin appear to share or miss drive configuration.
- The read-only clock mux registration assumes `tegra_pinctrl_probe()` has populated `platform_get_drvdata(pdev)` with a valid `struct tegra_pmx` and that `regs[1]` maps the mux-control bank.

## Test/Build Signals

- Build signal: compilation validates that all macro-expanded pin groups satisfy the shared Tegra pinctrl structure and that clock mux registration is available through `<linux/clk-provider.h>`.
- Probe signal: a Tegra20 device-tree node with `"nvidia,tegra20-pinmux"` should bind to `tegra20-pinctrl`; failure in `tegra_pinctrl_probe()` should prevent clock mux registration.
- GPIO signal: GPIO-capable pin IDs should align with the `"nvidia,tegra20-gpio"` controller numbering from 0 through `NUM_GPIOS - 1`.
- Runtime signal: pinctrl state application should correctly program mux, tristate, pull, and drive registers; clock debug or clock lookup should show the read-only `cdev1_mux`, `cdev2_mux`, and `csus_mux` registrations after probe.
