# Research: sources/linux/drivers/pinctrl/realtek/pinctrl-rtd1319d.c

## Purpose

This file is the Realtek DHC RTD1319D ISO-domain pin controller driver. It supplies the SoC-specific pin, group, function, mux, and electrical-configuration tables for RTD1319D, then registers a platform driver that delegates runtime pinctrl behavior to the common Realtek pinctrl core.

The driver is a data provider rather than an algorithmic implementation. Its key job is to encode the RTD1319D hardware register map and all valid pin-function combinations in a form consumable by `rtd_pinctrl_probe()`.

## Important APIs/Data Structures

- `enum rtd13xxd_iso_pins` defines numeric IDs for RTD1319D ISO pins. It includes GPIOs 0-23, USB CC pins, HIF pins, GPIOs 40-64, eMMC signals, GPIOs 78-81, location selectors, audio selectors, SC selectors, EJTAG selectors, boot/reset/test controls, and debug controls.
- `rtd1319d_iso_pins[]` maps those IDs to Linux-visible names with `PINCTRL_PIN()`. One notable reserved entry is `RTD1319D_ISO_GPIO_DUMMY_77`, exposed as `"dummy"` in the pin descriptor but not carried into the normal group table.
- `DECLARE_RTD1319D_PIN()` creates one-pin arrays; `RTD1319D_GROUP()` creates `struct rtd_pin_group_desc` entries from those arrays.
- `rtd1319d_pin_groups[]` lists the exported groups. The group list omits the dummy enum slot and includes pseudo-pin selector groups such as `ur2_loc`, `gspi_loc`, `sc0_loc`, `sc1_loc`, and several audio/EJTAG control groups.
- Function group arrays such as `rtd1319d_uart2_loc0_groups[]`, `rtd1319d_sc0_data0_groups[]`, and `rtd1319d_vtc_i2si_loc1_groups[]` define which pin groups participate in each named function.
- `rtd1319d_pin_functions[]` is the function catalog. It includes the base `gpio`/`nf`/`emmc` functions plus TP, smart-card (`sc0`, `sc1`, and data location variants), AO, GSPI, UART, I2C, PCIe, SDIO, Ethernet, SPI, PWM, QAM AGC, SPDIF, USB CC, VFD, SD/HIF, audio, VTC, fan, PLL test, IR, debug, EJTAG, disable/enable selectors, test loop, and PMIC power-up functions.
- `rtd1319d_iso_muxes[]` is indexed by `enum rtd13xxd_iso_pins` and encodes register offsets, masks, and function values with `RTK_PIN_MUX()`/`RTK_PIN_FUNC()`.
- `rtd1319d_iso_configs[]` and `rtd1319d_iso_sconfigs[]` encode pull/drive/electrical controls with `RTK_PIN_CONFIG()` and `RTK_PIN_SCONFIG()`.
- `rtd1319d_iso_pinctrl_desc` aggregates the complete table set for the common driver.

## Control Flow

`rtd1319d_pinctrl_init()` is registered with `arch_initcall()` and calls `platform_driver_register(&rtd1319d_pinctrl_driver)`. The platform driver matches device-tree nodes with `compatible = "realtek,rtd1319d-pinctrl"`.

On probe, `rtd1319d_pinctrl_probe()` calls `rtd_pinctrl_probe(pdev, &rtd1319d_iso_pinctrl_desc)`. The common Realtek pinctrl logic then owns Linux pinctrl registration and uses the static tables to service pin mux and pin configuration requests. On module exit, `rtd1319d_pinctrl_exit()` unregisters the platform driver.

## Dependencies

The file includes Linux module, OF, platform-device, and pinctrl headers. It depends on `pinctrl-rtd.h` for the Realtek-specific data structures, the shared probe helper, and the macro language used to define mux/config tables.

The API surface observed in this file includes `rtd_pinctrl_probe()`, `struct rtd_pinctrl_desc`, `struct rtd_pin_group_desc`, `struct rtd_pin_func_desc`, `struct rtd_pin_desc`, `struct rtd_pin_config_desc`, `struct rtd_pin_sconfig_desc`, and macros `RTK_PIN_MUX`, `RTK_PIN_FUNC`, `RTK_PIN_CONFIG`, `RTK_PIN_SCONFIG`, `SHIFT_LEFT`, `NA`, and `PADDRI_4_8`.

## Integration Points

- Device-tree integration is through the compatible string `realtek,rtd1319d-pinctrl` and `MODULE_DEVICE_TABLE(of, rtd1319d_pinctrl_of_match)`.
- The platform bus binds the node to `rtd1319d_pinctrl_driver`.
- The common Realtek pinctrl core consumes `rtd1319d_iso_pinctrl_desc`.
- Board pinctrl states and peripheral drivers must use the exact function and group strings declared here.
- This table integrates many peripheral surfaces: eMMC/NF, TP, smart-card, AO, GSPI, UARTs, I2C buses, PCIe, SDIO, Ethernet LED/PHY, SPI, PWM, QAM AGC, SPDIF, USB CC, VFD, SD/HIF, audio, VTC, PLL test, IR, test loop, PMIC power-up, and CPU EJTAG/debug routing.

## Risks

- RTD1319D's pin map is close to RTD1315E but not identical. RTD1319D places eMMC at enum slots 65-76, has real GPIOs 40-64, adds SC/TP/QAM/VFD/SDIO functions, and uses different mux offsets from RTD1315E.
- The dummy enum entry at 77 is not a normal group. Code that assumes every pin descriptor has a corresponding group could mis-handle it.
- Many functions require both signal pins and selector pseudo-groups, such as `sc0_data*` with `sc0_loc`, `sc1_data*` with `sc1_loc`, or audio/VTC functions with location selector groups. Omitting the selector can produce a partial pinctrl state.
- Several debug, tristate, and EJTAG functions share the same physical pins as ordinary peripheral functions. Incorrect mux values can expose debug paths or put pins into `iso_tristate`.
- Function names are string-linked across group arrays, function arrays, and mux descriptors. Typos compile if they are only string values but can fail at runtime lookup.
- The config and special-config tables use register offsets and bit positions with no local validation. A one-bit offset error can affect neighboring pin electrical controls.

## Test/Build Signals

- Kernel build coverage should catch missing declarations, invalid macros, and struct contract drift with `pinctrl-rtd.h`.
- Static consistency checks should verify that all function group strings exist in `rtd1319d_pin_groups[]`.
- Static consistency checks should also verify that all function names referenced inside `rtd1319d_iso_muxes[]` exist in `rtd1319d_pin_functions[]`.
- Probe validation requires a DT node with `realtek,rtd1319d-pinctrl`; successful binding confirms the descriptor reaches the common Realtek pinctrl core.
- Hardware smoke tests should cover at least eMMC/NF, one GPIO-only pin, UART0, both UART2 locations, both GSPI locations, I2C, SC0/SC1 data locations, SDIO, SD/HIF, PWM, USB CC, SPDIF, and one debug/tristate path.
