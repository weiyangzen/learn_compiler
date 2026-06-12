# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra234.c

## Purpose

This file provides the Tegra234 SoC pin controller descriptions for both the main pinmux block and the always-on pinmux block. It is a hardware table file: it defines pin IDs, pin descriptors, pin groups, mux functions, drive settings, register offsets, and bit positions, then registers a platform driver that selects the correct `struct tegra_pinctrl_soc_data` from device-tree match data.

## Important APIs/Data Structures

- Two anonymous enums define Tegra234 pin IDs. The first covers the main pinmux block, including DAP, QSPI, EQOS, SDMMC, PCIe, DP AUX, I2C, UART, SPI, CAN, UFS, GPIO, and control pins. The second covers a subset used for the AON block.
- `tegra234_pins[]` lists the main block `struct pinctrl_pin_desc` entries. `tegra234_aon_pins[]` lists AON descriptors for CAN, SPI2, UART3, I2C, SCE, power, battery, retention, and HDMI CEC pins.
- Per-pin arrays such as `eqos_txc_pe0_pins[]`, `pex_l10_rst_n_pag7_pins[]`, and `gen8_i2c_sda_pdd2_pins[]` define pinctrl groups.
- `enum tegra_mux_dt` and `tegra234_functions[]` provide the shared function namespace used by both main and AON SoC descriptors.
- `DRV_PINGROUP_ENTRY_Y/N` and `PIN_PINGROUP_ENTRY_Y/N` encode optional drive and pin-control register fields. They allow groups to carry valid register/bit fields or explicit `-1` no-entry fields.
- `PINGROUP(...)` combines mux alternatives, register offset, bank number, pull, high-voltage enable, loopback, input, low-power receiver, prebias buffer, and drive metadata into `struct tegra_pingroup` entries.
- `tegra234_pinctrl` describes the main block; `tegra234_pinctrl_aon` describes the AON block. Both set `schmitt_in_mux`, `drvtype_in_mux`, and `sfsel_in_mux`, while leaving `hsm_in_mux` false.

## Control Flow

`arch_initcall(tegra234_pinctrl_init)` registers `tegra234_pinctrl_driver`. Device-tree matching chooses between `"nvidia,tegra234-pinmux"` and `"nvidia,tegra234-pinmux-aon"` and stores the corresponding SoC-data pointer in the match entry. `tegra234_pinctrl_probe()` obtains that pointer with `device_get_match_data(&pdev->dev)` and passes it to `tegra_pinctrl_probe()`.

After probe, the shared Tegra pinctrl core uses the selected descriptor to expose the correct pin set. Main-domain nodes can access the large `tegra234_groups[]` table, while AON-domain nodes use `tegra234_aon_groups[]`. Both domains share the same function string table, so device tree mux names remain consistent across blocks.

## Dependencies

The file includes Linux module/device-table, platform, property, and pinctrl headers plus `"pinctrl-tegra.h"`. It depends on `device_get_match_data()`, `MODULE_DEVICE_TABLE(of, ...)`, `platform_driver_register()`, and the shared Tegra pinctrl structures and probe function. The code also depends on the generic pinctrl pin descriptor format and the platform bus's OF matching.

## Integration Points

- Device tree compatible strings: `"nvidia,tegra234-pinmux"` for the main controller and `"nvidia,tegra234-pinmux-aon"` for the always-on controller.
- Shared Tegra pinctrl core: both matched data objects are consumed by `tegra_pinctrl_probe()`.
- Pinctrl device-tree states: group names such as EQOS, QSPI, SDMMC1, PCIe, DP AUX, UART, SPI, CAN, and AON power/control pins are the names boards use for mux and configuration states.
- Kernel module metadata: `MODULE_DEVICE_TABLE(of, tegra234_pinctrl_of_match)` makes the match table visible for module autoloading.

## Risks

- Tegra234 has two pinctrl domains in one file. A pin accidentally placed in the wrong main/AON table would make the wrong controller expose or program it.
- Many drive entries use `DRV_PINGROUP_ENTRY_N(no_entry)` for hardware blocks that do not expose standard drive fields. Shared code must correctly ignore these sentinel fields.
- The `PINGROUP` macro combines several optional fields; mistakes in the positional arguments can swap unrelated hardware features such as high-voltage enable, input enable, or prebias buffer bits.
- `device_get_match_data()` must return non-null data for every compatible. A match entry without `.data` would pass a null SoC descriptor into the shared probe path.
- Shared function names across both domains simplify DT authoring but can hide domain-specific availability constraints until runtime.

## Test/Build Signals

Build signals include successful compilation of the large generated-style tables and successful OF module table generation. Runtime validation should include probing both compatible strings, verifying main and AON pin groups are exposed separately, applying representative states for EQOS, QSPI, SDMMC1, PCIe reset/clock-request, DP AUX HPD, UART/SPI/I2C, CAN, and AON power-control pins, and checking debugfs or pinctrl dumps for expected group/function names. Board-level testing is important because static compilation cannot prove register offsets, bank numbers, or bit positions.
