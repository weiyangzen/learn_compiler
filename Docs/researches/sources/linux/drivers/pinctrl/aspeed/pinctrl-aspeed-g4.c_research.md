# Research: sources/linux/drivers/pinctrl/aspeed/pinctrl-aspeed-g4.c

## Purpose
`pinctrl-aspeed-g4.c` describes the AST2400/Aspeed G4 pin controller to the Linux pinctrl, pinmux, and pinconf frameworks. Most of the file is declarative SoC data: it maps package pins and GPIO numbers to alternate functions, groups those pins into named peripheral functions, describes the SCU register bits that enable or disable each signal, and registers the resulting controller as the `"aspeed,ast2400-pinctrl"` platform driver.

## Important APIs/data structures
- Register constants such as `SCU80`, `SCU84`, `SCU88`, `SCU8C`, `SCU90`, `SCU94`, `SCUA0`, `SCUA4`, `SCUA8`, `SCUAC`, `HW_STRAP1`, and `HW_STRAP2` mirror AST2400 datasheet register offsets used by signal descriptors.
- Pin declaration macros (`SSSF_PIN_DECL`, `GPIO_PIN_DECL`, `PIN_DECL_1`, `PIN_DECL_2`, `PIN_DECL_`) expand into `struct aspeed_pin_desc`-style pin descriptions and signal expression lists defined by the shared Aspeed pinctrl headers.
- `FUNC_GROUP_DECL(...)` declares pin groups for each mux function; the file later exposes 152 `ASPEED_PINCTRL_GROUP(...)` entries and 152 `ASPEED_PINCTRL_FUNC(...)` entries.
- `aspeed_g4_pins[ASPEED_G4_NR_PINS]` exposes 224 pinctrl pin descriptors. The physical GPIO-capable range is effectively 220 pins, with four additional non-GPIO USB pins accounted for.
- `aspeed_g4_configs[]` maps generic pinconf operations to SCU bits for pull-down, bias disable, drive strength, ADC pull-down, RGMII electrical settings, and GPIO D/E passthrough debounce flags.
- `aspeed_g4_pin_config_map[]` translates generic pinconf arguments into bit values, notably pull-down enable/disable and 8 mA versus 16 mA drive strength.
- `aspeed_g4_ops`, `aspeed_g4_pinctrl_data`, and `aspeed_g4_pinctrl_desc` bind the SoC-specific tables to the shared Aspeed pinmux, pinctrl, and pinconf helper callbacks.

## Control flow
- During `arch_initcall`, `aspeed_g4_pinctrl_init()` registers `aspeed_g4_pinctrl_driver`.
- The platform bus matches either `"aspeed,ast2400-pinctrl"` or the legacy `"aspeed,g4-pinctrl"` compatible string and calls `aspeed_g4_pinctrl_probe()`.
- Probe assigns monotonically increasing pin numbers to `aspeed_g4_pins[]`, then delegates registration to the common `aspeed_pinctrl_probe()` with `aspeed_g4_pinctrl_desc` and `aspeed_g4_pinctrl_data`.
- Runtime pinctrl operations flow through shared callbacks:
  - function enumeration uses `aspeed_pinmux_get_fn_count()`, `aspeed_pinmux_get_fn_name()`, and `aspeed_pinmux_get_fn_groups()`;
  - mux selection uses `aspeed_pinmux_set_mux()`, which calls the SoC-specific `aspeed_g4_sig_expr_set()`;
  - GPIO requests use `aspeed_gpio_request_enable()`;
  - pin and group config operations use `aspeed_pin_config_*()` helpers.
- `aspeed_g4_sig_expr_set()` iterates each descriptor in a signal expression, computes the enable or disable bit pattern, skips most strap bits as read-only policy, updates writable SCU fields with `regmap_update_bits()`, then re-evaluates the expression and returns `-EPERM` if the requested state could not be achieved.

## Dependencies
- Linux pinctrl, pinmux, and generic pinconf frameworks provide the external driver API.
- The shared Aspeed pinctrl implementation in `pinctrl-aspeed.h` and `pinmux-aspeed.h` defines the declaration macros, `struct aspeed_pinctrl_data`, `struct aspeed_sig_expr`, `struct aspeed_sig_desc`, mux evaluation, GPIO fallback, and pinconf helpers.
- The driver depends on an SCU syscon regmap supplied by common Aspeed probing; all G4 signal descriptors in this file are evaluated against `ctx->maps[ASPEED_IP_SCU]`.
- Device tree supplies the matching platform device through `"aspeed,ast2400-pinctrl"` or legacy `"aspeed,g4-pinctrl"`.
- Register definitions intentionally include non-pinmux SCU registers, because some functions are controlled by reset, strap, MAC clock, or miscellaneous SCU state rather than only the multi-function pin registers.

## Integration points
- Board device trees select peripheral functions by referring to the function and group names exported from `aspeed_g4_functions[]` and `aspeed_g4_groups[]`.
- GPIO ownership is integrated with pinmux through `.gpio_request_enable` and `.strict = true`, preventing simultaneous unrelated GPIO and alternate-function use.
- Pin configuration integrates with generic `pinconf` properties such as `bias-pull-down`, `bias-disable`, `drive-strength`, and `input-debounce`.
- Function coverage includes common AST2400 peripherals: Ethernet RMII/RGMII and MDIO, SD1/SD2, I2C3-I2C14, UARTs, LPC/LPCRST, SPI1 and SPI passthrough/debug, VGA/VPI/VPO, ADC0-ADC15, PWM0-PWM7, USB, ROM, ACPI/SIO, SGPIO, and watchdog reset outputs.
- The file preserves a legacy compatible string even though bindings removed it, so older device trees can still bind.

## Risks
- The file is primarily generated-looking table data; the main risk is transcription drift between datasheet pin/register mappings and macro declarations.
- Strap registers are mostly treated as read-only. Functions depending on immutable strap state may fail to deconfigure or configure and surface as `-EPERM` after expression re-evaluation.
- The explicit strap exceptions for GPIO D/E passthrough and SPI1 mode are policy-sensitive because they allow software to alter selected hardware strap effects.
- `aspeed_g4_sig_expr_set()` returns `-ENODEV` if the expected regmap is missing, so probe/common syscon setup must be correct before muxing can work.
- Passthrough debounce is only partially supported: enable bits live in SCU via pinctrl, but the debounce period lives in the GPIO controller.
- Pin count handling intentionally accounts for invalid GPIOY4-GPIOY7 and extra USB pins, so array order and pin numbering must stay aligned with GPIO bank assumptions.

## Test/build signals
- Compile-time coverage comes from building the Aspeed pinctrl driver with Linux pinctrl, pinmux, pinconf, regmap, and platform-driver support enabled.
- Device-tree binding success is visible when an AST2400 pinctrl node matching `"aspeed,ast2400-pinctrl"` probes and registers `aspeed-g4-pinctrl`.
- Runtime debug signals include pinctrl debugfs output through `aspeed_pinctrl_pin_dbg_show()` and errors from mux requests returning `-ENODEV`, regmap update failures, or `-EPERM` after failed re-evaluation.
- Functional board tests should exercise representative mux groups, especially strap-dependent paths, GPIO fallback, RGMII drive-strength/pull-down configuration, ADC pull-down configuration, and GPIO D/E passthrough debounce enable bits.
