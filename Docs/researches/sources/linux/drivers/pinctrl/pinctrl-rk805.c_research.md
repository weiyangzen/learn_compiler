# Research: sources/linux/drivers/pinctrl/pinctrl-rk805.c

## Purpose

`pinctrl-rk805.c` is the pinctrl and GPIO driver for the small GPIO-capable pin blocks embedded in Rockchip RK805, RK806, and RK816 PMICs. It exposes the PMIC pins through the kernel pinctrl, pinmux, pinconf, and gpiolib interfaces while using the parent RK808 MFD regmap for all hardware access.

The driver handles only a few pins per PMIC variant: RK805 has two output-only GPIOs, RK806 has three power-control GPIO/DVS pins with several alternate functions, and RK816 has one pin that can be either GPIO or thermistor. Variant selection happens at probe from the parent `struct rk808` ID.

## Important APIs/Data Structures

- `struct rk805_pctrl_info` is the per-device state. It stores the parent `struct rk808`, local `struct gpio_chip`, mutable copy of `struct pinctrl_desc`, selected pin/function/group tables, and per-pin register masks.
- `struct rk805_pin_config` describes the register layout for one PMIC pin: value register, optional function register/mask, optional direction mask, and output value mask.
- `struct rk805_pin_function` and `struct rk805_pin_group` provide the pinmux function/group metadata consumed by pinctrl core callbacks.
- Static variant tables define descriptors and register masks: `rk805_pins_desc`, `rk806_pins_desc`, `rk816_pins_desc`, matching function arrays, group arrays, and `rk805_gpio_cfgs`/`rk806_gpio_cfgs`/`rk816_gpio_cfgs`.
- Pinctrl-facing APIs are `rk805_pinctrl_ops`, `rk805_pinmux_ops`, and `rk805_pinconf_ops`; GPIO-facing APIs are bundled in `rk805_gpio_chip`.

## Control Flow

Probe starts in `rk805_pinctrl_probe()`. It attaches the platform device firmware node to the parent device node, allocates `rk805_pctrl_info`, copies the generic pinctrl and GPIO descriptors, and selects the variant-specific tables based on `pci->rk808->variant`. Unsupported parent variants fail with `-EINVAL`.

After table selection, probe registers the GPIO chip with `devm_gpiochip_add_data()`, registers pinctrl with `devm_pinctrl_register()`, then links GPIO offsets to pinctrl pins via `gpiochip_add_pin_range()`.

GPIO reads and writes use `regmap_read()` and `regmap_update_bits()` against the parent PMIC regmap. Direction is optional: RK805 has no direction mask and is treated as output-only, while RK806/RK816 update the direction bit through `rk805_pmx_gpio_set_direction()`.

Pinmux requests call `_rk805_pinctrl_set_mux()`, which shifts the requested mux value into the configured function mask and writes it to the PMIC function register. GPIO requests choose the GPIO mux value per variant: RK805 GPIO, RK806 function 5, or RK816 GPIO. Pinconf supports `PIN_CONFIG_LEVEL` and, where direction exists, `PIN_CONFIG_INPUT_ENABLE`.

## Dependencies

- Parent MFD data and register definitions come from `linux/mfd/rk808.h`.
- Hardware access depends on the parent `rk808->regmap`; this driver does not map MMIO itself.
- It depends on gpiolib (`linux/gpio/driver.h`) and pinctrl core headers, including generic pinconf helpers.
- Device matching is by platform driver name `"rk805-pinctrl"` rather than an OF match table in this file, so creation is expected from the parent MFD cell.

## Integration Points

- Integrates under the RK808-family MFD driver through `dev_get_drvdata(pdev->dev.parent)` and `device_set_node()` inheritance.
- Exposes a `gpio_chip` labelled `"rk805-gpio"` with sleeping GPIO operations because PMIC register access can sleep.
- Exposes pinctrl maps through `pinconf_generic_dt_node_to_map_pin()` and frees them with `pinctrl_utils_free_map()`.
- Device-tree or firmware consumers can request GPIOs through gpiolib or request pin mux/config states through pinctrl; both paths converge on the same register masks.

## Risks

- `_rk805_pinctrl_set_mux()` logs an error on failed `regmap_update_bits()` but returns `0` unconditionally, which can hide function-selection failures from pinctrl callers.
- `rk805_pinconf_set()` does not check return values from `rk805_gpio_set()` or `rk805_pmx_gpio_set_direction()` for `PIN_CONFIG_LEVEL` and `PIN_CONFIG_INPUT_ENABLE`, so failed writes may be reported as success.
- The implementation assumes group selector equals pin offset in `rk805_pinctrl_set_mux()`. That holds for the current one-pin-per-group tables, but future multi-pin groups or reordered tables would break the assumption.
- RK805 output-only behavior is encoded by a zero direction mask. Attempts to enable input on RK805 intentionally return `-ENOTSUPP`, so board descriptions must not request input mode for those pins.

## Test/Build Signals

- Compile coverage comes from enabling the RK805/RK806/RK816 PMIC pinctrl driver and the RK808 MFD definitions. The file should build as a platform driver module with `module_platform_driver()`.
- Runtime probe signals include successful parent `rk808` data lookup, successful GPIO chip registration, pinctrl registration, and pin range registration.
- Functional validation should cover GPIO get/set, output direction, RK806/RK816 input direction, variant-specific GPIO mux selection, thermistor-vs-GPIO selection on RK816, and error handling on regmap failures.
