# Research: sources/linux/drivers/pinctrl/aspeed/pinctrl-aspeed-g5.c

## Purpose
`pinctrl-aspeed-g5.c` describes the AST2500/Aspeed G5 pin controller for the Linux pinctrl subsystem. Like the G4 driver, it is mainly declarative SoC data: package pins, GPIO numbers, signal expressions, mux groups, function names, and pin configuration ranges. It additionally handles AST2500-specific mux bits that live outside the SCU, notably in graphics and LPC register blocks exposed through external syscon regmaps.

## Important APIs/data structures
- Register constants cover SCU offsets (`SCU2C`, `SCU3C`, `SCU48`, `SCU80` through `SCUAC`, `HW_STRAP1`, `HW_STRAP2`, `HW_REVISION_ID`) plus AST2500-specific external offsets such as `GFX064` and `LHCR0`.
- `ASPEED_G5_NR_PINS` is 236, and `aspeed_g5_pins[]` contains 232 explicit `ASPEED_PINCTRL_PIN(...)` entries with reserved/implicit numbering gaps represented by the fixed array size.
- Signal declaration macros (`SSSF_PIN_DECL`, `GPIO_PIN_DECL`, `PIN_DECL_1`, `PIN_DECL_2`, `PIN_DECL_`) define pin-level mux alternatives and expression lists.
- `FUNC_GROUP_DECL(...)` exports 167 pin groups and 167 functions through `aspeed_g5_groups[]` and `aspeed_g5_functions[]`.
- `COND1` and `COND2` encode shared mux prerequisites used by several signal expressions, such as SCU90 bit 6 and SCU94 bits 1:0.
- `aspeed_g5_configs[]` maps generic pinconf properties onto SCU bits for bank pull-downs, bias disable, RGMII drive strength, ADC pull-downs, and GPIO D/E passthrough debounce.
- `aspeed_g5_acquire_regmap()` lazily resolves SCU, GFX, and LPC regmaps for signal descriptors that target multiple IP blocks.
- `aspeed_g5_ops` provides both `.eval = aspeed_g5_sig_expr_eval` and `.set = aspeed_g5_sig_expr_set`, because G5 evaluation must understand non-SCU regmaps.

## Control flow
- `aspeed_g5_pinctrl_init()` runs at `arch_initcall` time and registers `aspeed_g5_pinctrl_driver`.
- The platform driver matches `"aspeed,ast2500-pinctrl"` or legacy `"aspeed,g5-pinctrl"`, then calls `aspeed_g5_pinctrl_probe()`.
- Probe assigns each pin descriptor its array index as the pin number, stores `&pdev->dev` in `aspeed_g5_pinctrl_data.pinmux.dev` so external phandles can be resolved later, and delegates to `aspeed_pinctrl_probe()`.
- Standard pinctrl operations enumerate groups and pins via shared Aspeed helpers; mux selection flows from `aspeed_pinmux_set_mux()` into `aspeed_g5_sig_expr_set()`.
- `aspeed_g5_acquire_regmap()` returns the SCU map when available, lazily parses `aspeed,external-nodes` phandle 0 for GFX, lazily parses phandle 1 for LPC, validates that the LPC parent is `"aspeed,ast2500-lpc-v2"`, caches successful maps, and returns negative error pointers on invalid or missing mappings.
- `aspeed_g5_sig_expr_eval()` walks all descriptors in an expression, acquires the descriptor's target regmap, and requires every descriptor to evaluate successfully.
- `aspeed_g5_sig_expr_set()` computes requested descriptor bit values, skips most read-only strap bits, handles AST2500 strap clearing by writing complement bits to `HW_REVISION_ID`, updates the target register with `regmap_update_bits()`, and re-evaluates the expression to catch immutable strap or prerequisite failures.

## Dependencies
- Linux pinctrl, pinmux, generic pinconf, platform-driver, OF, syscon, and regmap infrastructure.
- Shared Aspeed pinctrl definitions in `pinctrl-aspeed.h` provide declaration macros, common data structures, mux dispatch, pinconf helpers, and descriptor evaluation.
- SCU regmap support is required for nearly all mux and pinconf operations.
- GFX and LPC mux support depends on device tree `aspeed,external-nodes` phandles and on syscon-compatible target nodes; LPC additionally depends on the parent node being compatible with `"aspeed,ast2500-lpc-v2"`.
- Pinconf depends on the generic pinconf property IDs used in `aspeed_g5_pin_config_map[]`, especially bias and drive-strength encodings.

## Integration points
- Device trees consume the exported group and function names to select AST2500 peripheral modes.
- The driver integrates with GPIO through `.gpio_request_enable` and strict pinmux ownership, so GPIO requests can force the GPIO function while preventing unsafe sharing.
- External-node integration is the major G5 addition: graphics-related VPO/CRT signal expressions can touch GFX state, and LPC/LHCR-controlled signals can touch the LPC block instead of only the SCU.
- Function coverage includes AST2500 peripherals such as RMII/RGMII, MDIO, SD1/SD2, I2C1-I2C14, UARTs, LPC/LPCPLUS/LPCHC/eSPI, SPI1/SPI2/FWSPI/PNOR, VGA/VPI/VPO, ADC0-ADC15, PWM0-PWM7, USB, ACPI/SIO, SGPIO, SALT, watchdog reset, and DASH-related pins.
- The legacy `"aspeed,g5-pinctrl"` compatible remains accepted for old device trees even though bindings removed it.

## Risks
- Large mux tables are vulnerable to off-by-one pin numbering and datasheet transcription errors; this file has a larger fixed pin array than the number of explicit pin descriptors.
- Missing or malformed `aspeed,external-nodes` phandles make GFX/LPC-backed functions fail at mux time with `-ENODEV` or other regmap errors.
- `aspeed_g5_acquire_regmap()` validates the LPC parent and caches regmaps; incorrect device-tree topology can break only the subset of functions using that IP, which may be hard to notice in broad boot tests.
- Strap handling is more delicate than G4 because AST2500 clears set bits in `SCU70` through writes to `SCU7C`/`HW_REVISION_ID`; wrong values can leave expressions failing re-evaluation.
- Like G4, passthrough debounce is only partially supported because pinctrl owns the enable bits while the GPIO controller owns the debounce period.
- Conditional descriptors (`COND1`, `COND2`) mean enabling a signal may require unrelated prerequisite mux state, so conflicts can appear as `-EPERM` even when the direct pin bit was writable.

## Test/build signals
- Compile-time validation comes from building the AST2500 pinctrl driver with OF, syscon/regmap, pinctrl, pinmux, and generic pinconf enabled.
- Probe success is visible as registration of `aspeed-g5-pinctrl` for an `"aspeed,ast2500-pinctrl"` node.
- Runtime signals include `dev_err()` messages when a descriptor's IP regmap cannot be acquired, `-EPERM` from failed post-write expression evaluation, and debugfs pin state through the common Aspeed pinctrl debug callback.
- Board-level tests should cover SCU-only muxes, GFX-backed VPO/CRT muxes, LPC/eSPI-related muxes, GPIO request fallback, RGMII drive strength and bias settings, ADC pull-downs, and passthrough debounce bits.
