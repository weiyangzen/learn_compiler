# Research: sources/linux/drivers/pinctrl/aspeed/pinctrl-aspeed-g6.c

## Purpose

This file is the AST2600/Aspeed generation 6 pin controller description and platform driver. It supplies the SoC-specific pin, group, function, mux expression, and pin configuration tables consumed by the shared Aspeed pinctrl core in `pinctrl-aspeed.c` and the shared expression helpers in `pinmux-aspeed.c`.

## Important APIs/data structures

- `ASPEED_G6_NR_PINS` declares 258 pins, with package-ball macros such as `M24`, `K26`, and `D7` used as numeric pin identifiers.
- SCU register offset macros such as `SCU400`, `SCU500`, `SCU610`, and `SCUC20` define the System Control Unit register addresses used in mux and pinconf descriptors.
- Macro calls from `pinmux-aspeed.h` (`SIG_EXPR_LIST_DECL_SESG`, `PIN_DECL_2`, `PIN_DECL_4`, `FUNC_GROUP_DECL`, `ASPEED_PINCTRL_PIN`, `ASPEED_PINCTRL_GROUP`, and `ASPEED_PINCTRL_FUNC`) generate static expression descriptors, per-pin priority lists, groups, and functions.
- `aspeed_g6_pins`, `aspeed_g6_groups`, and `aspeed_g6_functions` are the pinctrl framework-visible tables.
- `aspeed_g6_configs` maps generic pinconf parameters to SCU register bits for pull-up, pull-down, bias disable, drive strength, and power source settings.
- `aspeed_g6_pin_config_map` translates generic pinconf arguments to register field values, including drive strengths of 4/8/12/16 mA and power sources of 3300/1800 mV.
- `aspeed_g6_sig_expr_set()` is the AST2600-specific mux write callback used through `struct aspeed_pinmux_ops`.

## Control flow

At init time `arch_initcall(aspeed_g6_pinctrl_init)` registers `aspeed_g6_pinctrl_driver`. Device-tree matching on `aspeed,ast2600-pinctrl` invokes `aspeed_g6_pinctrl_probe()`, which normalizes `aspeed_g6_pins[i].number = i` before calling the shared `aspeed_pinctrl_probe()`.

Runtime mux requests enter the shared pinmux ops table: group/function enumeration is handled by shared helpers, while `.set_mux` calls `aspeed_pinmux_set_mux()`. That shared routine eventually calls `aspeed_g6_sig_expr_set()` for each selected expression. The G6 setter walks every descriptor in an expression, computes the requested enable or disable value, writes the masked value via regmap, and re-evaluates the expression. Strap registers `SCU500` and `SCU510` get special write-1-clear handling through their paired clear registers before the normal update.

Pin configuration requests use the shared Aspeed pinconf callbacks with the G6 `configs` and `confmaps` arrays. Group pinconf applies the same config to every pin in the selected group.

## Dependencies

The file includes Linux platform, init, bitops, io, and pinctrl headers. It depends directly on `pinctrl-aspeed.h` for `struct aspeed_pinctrl_data`, pinconf macros, and shared callback declarations, and indirectly on `pinmux-aspeed.h` for expression, group, and function macros. It depends on `../core.h` and `../pinctrl-utils.h` for pinctrl core registration and device-tree map cleanup.

## Integration points

The main integration point is the `pinctrl_desc` named `aspeed_g6_pinctrl_desc`, which binds the SoC tables to `pinctrl_ops`, `pinmux_ops`, and `pinconf_ops`. The device-tree compatible string is `aspeed,ast2600-pinctrl`. Hardware register access is provided by the parent syscon regmap established by `aspeed_pinctrl_probe()`.

The generated groups/functions expose many AST2600 peripherals, including MDIO, I2C/I3C, LPC/eSPI, UARTs, PWM/TACH, USB, SD/eMMC, MAC/RGMII/RMII, SPI, ADC, and GPIO-oriented functions. GPIO request integration uses the shared `.gpio_request_enable` callback with `.strict = true`.

## Risks

The file is highly table-driven, so copy/paste mistakes in pin numbers, group membership, priority order, or register descriptors can silently route the wrong hardware function even when the code compiles. Strap register writes are especially sensitive because they can be write-protected or semantically shared with boot configuration. A mismatch between `ASPEED_G6_NR_PINS`, the numeric pin macros, and `aspeed_g6_pins` can break group lookup or pinconf range matching. The callback object is named `aspeed_g5_ops` even though it is used for G6, which is harmless at runtime but easy to misread during maintenance.

## Test/build signals

Build coverage should include compiling the AST2600 pinctrl driver with the shared Aspeed files. Useful static signals are warnings from duplicate macro-generated symbols, missing group/function symbols, or mismatched array initializers. Runtime validation should confirm probe under an `aspeed,ast2600-pinctrl` syscon child, successful pinctrl registration, representative mux transitions, GPIO requests, pull-up/pull-down toggles, drive-strength values, and power-source settings. Expression re-evaluation failures return `-EPERM`, which is a direct signal that register writes did not produce the requested mux state.
