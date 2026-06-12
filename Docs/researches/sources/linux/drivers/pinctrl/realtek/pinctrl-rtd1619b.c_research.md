# Research: sources/linux/drivers/pinctrl/realtek/pinctrl-rtd1619b.c

## Purpose

This file is the Realtek DHC RTD1619B ISO-domain pin controller driver. It declares the SoC-specific pin list, pin groups, mux functions, register field encodings, and electrical configuration tables for RTD1619B, then registers a platform driver that passes those tables to the shared Realtek pinctrl implementation.

Compared with the RTD13xx variants, this table covers a larger and different mux layout with dedicated SPI pins, eMMC/SPI alternatives, SDIO location selection, HI location and width controls, ISO GSPI routing, PCIe2, PWM open-drain controls, and additional EJTAG endpoints.

## Important APIs/Data Structures

- `enum rtd16xxb_iso_pins` defines the pin IDs for GPIOs 0-76, eMMC, SPI, USB CC, HIF, UART/IR, selector pseudo-pins, PWM open-drain selector controls, EJTAG selectors, and audio/GSPI location selectors.
- `rtd1619b_iso_pins[]` exposes those IDs as Linux `pinctrl_pin_desc` names through `PINCTRL_PIN()`.
- `DECLARE_RTD1619B_PIN()` creates single-pin arrays; unlike the RTD13xx files, this macro does not mark the arrays `__maybe_unused`.
- `RTD1619B_GROUP()` builds `struct rtd_pin_group_desc` entries, and `rtd1619b_pin_groups[]` exports the full group set.
- Function group arrays define both ordinary peripheral functions and selector-backed functions. Examples include `rtd1619b_sdio_loc0_groups[]`, `rtd1619b_iso_gspi_loc1_groups[]`, `rtd1619b_pwm_open_drain_groups[]`, and the multiple EJTAG location arrays for SCPU/ACPU/VCPU/VE3/AUCPU0/AUCPU1.
- `rtd1619b_pin_functions[]` is the function catalog. It covers `gpio`, `nf`, `nf_spi`, `spi`, `pmic`, SPDIF variants, `emmc_spi`, `emmc`, SC, UART, GSPI and ISO GSPI, I2C, PWM, Ethernet, VFD, PCIe1/PCIe2, SD, SDIO locations, HI/HIF, fan, PLL test, USB CC, IR, audio, TP, AO, disable/enable functions, EJTAG, serial flash, ARM trace debug, PWM drive mode, standby debug, and test loop disable.
- `rtd1619b_iso_muxes[]` encodes mux register offsets and bit masks with `RTK_PIN_MUX()` and possible functions with `RTK_PIN_FUNC()`. RTD1619B uses narrower and more varied bitfields than the RTD13xx files, including some one-bit mux fields and some multi-bit fields with larger encoded values.
- `rtd1619b_iso_configs[]` and `rtd1619b_iso_sconfigs[]` define electrical config and special config metadata. Config coverage includes SPI, eMMC, USB CC, GPIOs, HIF, UART, and related pins.
- `rtd1619b_iso_pinctrl_desc` aggregates all table pointers and counts for the common probe path.

## Control Flow

`rtd1619b_pinctrl_init()` is registered via `arch_initcall()` and registers `rtd1619b_pinctrl_driver`. The platform driver's OF match table selects nodes with `compatible = "realtek,rtd1619b-pinctrl"`.

When a matching platform device probes, `rtd1619b_pinctrl_probe()` calls `rtd_pinctrl_probe(pdev, &rtd1619b_iso_pinctrl_desc)`. From there, the shared Realtek pinctrl code uses the descriptor tables for pinctrl registration, function selection, mux register updates, and pin configuration. `rtd1619b_pinctrl_exit()` unregisters the driver on module exit.

## Dependencies

The file includes `linux/module.h`, `linux/of.h`, `linux/platform_device.h`, and `linux/pinctrl/pinctrl.h`.

It depends on the local `pinctrl-rtd.h` interface for Realtek pinctrl data types and macros. From this source file, the observed dependencies are `rtd_pinctrl_probe()`, `struct rtd_pinctrl_desc`, `struct rtd_pin_group_desc`, `struct rtd_pin_func_desc`, `struct rtd_pin_desc`, `struct rtd_pin_config_desc`, `struct rtd_pin_sconfig_desc`, and macros `RTK_PIN_MUX`, `RTK_PIN_FUNC`, `RTK_PIN_CONFIG`, `RTK_PIN_SCONFIG`, `SHIFT_LEFT`, `NA`, and `PADDRI_4_8`.

## Integration Points

- Device-tree binding is through `realtek,rtd1619b-pinctrl`.
- The Linux platform bus binds the node to `rtd1619b_pinctrl_driver`.
- The common Realtek pinctrl layer consumes `rtd1619b_iso_pinctrl_desc`.
- Board pinctrl states must use group/function strings from this file exactly.
- Peripheral integration spans eMMC/NF, dedicated SPI, PMIC SPI chip-select use, UARTs, I2C, PWM and PWM open-drain controls, Ethernet LED/PHY/clock, smart-card, VFD, PCIe1/PCIe2, SD/SDIO, HIF/HI, USB CC, IR, audio/VTC, TP, AO, PLL/debug/test, serial flash enable, ARM trace debug, and multiple CPU EJTAG routes.

## Risks

- RTD1619B's mux encoding differs sharply from RTD13xx. Many eMMC/SPI fields are two bits, some GPIOs use one-bit fields, and some EJTAG entries use encoded values such as `0x10`. Reusing RTD13xx assumptions would program wrong masks or values.
- Some function arrays have implicit location semantics without always including a selector pseudo-group. For example VTC and AI group arrays differ from RTD13xx variants, so DTS authors must match this file's function model rather than another SoC's.
- Dedicated SPI pins overlap with NF/SPI/PMIC use, and eMMC data pins also support `nf_spi`. Wrong muxing could conflict boot storage, flash, and PMIC access.
- PWM open-drain mode is modeled as functions over pseudo-groups (`pwm_01_open_drain_en_loc*`, `pwm_23_open_drain_en_loc*`). Misuse can change electrical behavior without changing the visible signal pin group.
- EJTAG routing is broad and includes SCPU, ACPU, VCPU, VE3, AUCPU0, and AUCPU1 location selectors. Accidental enablement can steal pins from ordinary peripheral functions.
- The file lacks `MODULE_DEVICE_TABLE(of, ...)` while the RTD1315E and RTD1319D files include one. If this driver is built as a module, OF module autoload behavior may differ.
- String mismatches between mux entries, function descriptors, and board DTS pinctrl states are runtime integration risks because the strings are not type-checked.

## Test/Build Signals

- Kernel build coverage should compile this source with the Realtek pinctrl core and catch missing macros, declarations, or type changes.
- Static consistency checks should confirm every group string referenced by `rtd1619b_*_groups[]` appears in `rtd1619b_pin_groups[]`.
- Static consistency checks should confirm every function name used in `RTK_PIN_FUNC()` entries appears in `rtd1619b_pin_functions[]`.
- Probe validation requires a platform device with compatible `realtek,rtd1619b-pinctrl`; successful probe shows that `rtd_pinctrl_probe()` accepted the descriptor.
- Hardware validation should cover eMMC/NF, dedicated SPI and PMIC use, UART0/UART2, GSPI and ISO GSPI locations, I2C, PWM plus open-drain mode, Ethernet, SDIO locations, SD/HIF, USB CC, PCIe1/PCIe2, audio/VTC, and at least one EJTAG disable/location path.
