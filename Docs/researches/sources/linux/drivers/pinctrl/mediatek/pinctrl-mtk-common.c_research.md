# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-common.c

## Purpose

`pinctrl-mtk-common.c` is the legacy shared MediaTek pinctrl implementation. It turns `struct mtk_pinctrl_devdata` and `struct mtk_desc_pin` tables into Linux pinctrl groups, pinmux functions, generic pinconf handling, a GPIO chip, and an EINT bridge for older MediaTek SoC drivers such as MT8365 and MT8516.

## Important APIs/data structures

- `mtk_gpio_functions[]` exposes generic function selectors `"func0"` through `"func15"` used by the legacy DT pinmux encoding.
- `mtk_get_regmap()` selects `regmap1` or `regmap2` for SoCs with split pull-related register maps.
- `mtk_get_port()` calculates port register spacing from `mode_shf`, `port_mask`, and `port_shf`.
- GPIO helpers implement direction, set, get, get-direction, to-IRQ, and set-config callbacks for `gpio_chip`.
- `mtk_pconf_spec_set_ies_smt_range()` and `mtk_pctrl_spec_pull_set_samereg()` are exported-style common helpers used by SoC data callbacks for irregular IES/SMT and special PUPD/R1/R0 layouts.
- `mtk_pconf_parse_conf()` maps generic pinconf parameters to pull, input-enable, output level, Schmitt, and drive-strength operations.
- DT mapping functions parse child nodes with `pinmux` properties and generic pinconf data into mux and config maps.
- `mtk_pctrl_init()` is the main initializer, and `mtk_pctrl_common_probe()` is the match-data based platform probe wrapper.

## Control flow

Probe starts in `mtk_pctrl_common_probe()` or a direct `mtk_pctrl_init()` caller. The initializer gets the pinctrl regmap from `mediatek,pctl-regmap` or an explicit argument, optionally obtains a second regmap, stores the SoC devdata, builds one pinctrl group per pin, copies pin descriptors into a `pinctrl_desc`, registers pinctrl, allocates and registers a GPIO chip, adds a GPIO-to-pin range, and initializes EINT when the SoC advertises AP EINT lines.

Pinctrl state parsing enters `mtk_pctrl_dt_node_to_map()`, walks child nodes, reads packed `pinmux` values, validates pin and function selectors, adds mux maps, and attaches parsed generic pinconf maps. Mux selection validates the function against the per-pin function list and writes the mode field. GPIO requests locate the per-pin GPIO mux function, switch the pin to GPIO, and enable input. Pinconf requests call `mtk_pconf_parse_conf()`, which dispatches to pull, drive, IES/SMT, GPIO output level, and direction helpers.

EINT integration creates a `struct mtk_eint`, maps the platform resource, parses the IRQ, fills GPIO translation callbacks, and calls `mtk_eint_do_init()`. EINT callbacks translate EINT numbers to pin descriptors, set interrupt mux mode, force input direction, enable input buffers, and read GPIO state.

## Dependencies

The file depends on Linux pinctrl, pinmux, generic pinconf, GPIO, regmap, syscon, platform, OF, IRQ, and PM APIs. It depends on `pinctrl-mtk-common.h` for legacy SoC data formats and on `mtk-eint.h` for interrupt-controller integration. SoC-specific files provide pin arrays, register offsets, special callback tables, drive classes, and EINT hardware data.

## Integration points

Legacy SoC drivers integrate by passing `struct mtk_pinctrl_devdata` through OF match data or a direct initializer call. Device trees integrate through `mediatek,pctl-regmap`, optional second regmap phandle, child pinctrl state nodes with `pinmux`, and generic pinconf properties. GPIO users integrate through the registered `gpio_chip`, pinctrl users through one-pin groups, and interrupt users through the EINT GPIO translation callbacks. Suspend and resume integrate through exported `mtk_eint_pm_ops`.

## Risks

- Many register operations ignore `regmap_write()` return values, so hardware access failures can be hidden until later behavior is wrong.
- `mtk_get_regmap()` uses the second regmap only for `pin >= type1_start && pin < type1_end`; start/end off-by-one mistakes are easy in SoC data.
- The DT parser treats each pin as its own group, so group-level config maps are really single-pin configs; consumers expecting multi-pin atomic groups may be surprised.
- Function validation depends on each pin's function array ending with a zeroed sentinel from the `MTK_PIN` macro.
- Special IES/SMT and pull helpers return `-EINVAL` when a pin is not found, so a missing SoC table entry can block otherwise valid generic pinconf requests.
- EINT initialization only runs when `data->eint_hw.ap_num > 0`, and `mtk_eint_init()` returns `-ENODEV` if the DT node lacks `interrupt-controller`; SoC data and DT must agree.

## Test/build signals

Build coverage should compile several legacy SoC users that exercise normal and special pull, IES/SMT, drive, GPIO, pinmux, and EINT paths. Runtime tests should probe a legacy pinctrl node, parse multiple child state nodes, request mux functions, request GPIO mode, set input and output direction, read and write GPIO data, apply pull-up/down/disable and drive-strength configs, call GPIO debounce through `.set_config`, map GPIOs to IRQs, and suspend/resume EINT state.
