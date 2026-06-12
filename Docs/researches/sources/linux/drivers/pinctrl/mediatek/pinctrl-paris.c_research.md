# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-paris.c

## Purpose

This file implements the MediaTek Paris common pinctrl, pinmux, pinconf, GPIO, and EINT integration layer for newer MediaTek SoCs. SoC drivers supply `struct mtk_pin_soc` data and pin descriptor tables; this file turns those tables into Linux pinctrl groups/functions, GPIO chips, pin configuration handlers, device-tree mappings, debug output, and suspend/resume support for EINT.

## Important APIs/Data Structures

- `mtk_custom_bindings[]`: custom pinconf DT parameters for `mediatek,tdsel`, `mediatek,rdsel`, advanced pull, and advanced drive settings.
- `mtk_gpio_functions[]`: generic function selector names `func0` through `func15`.
- `mtk_pinconf_get()` / `mtk_pinconf_set()`: standard and MediaTek-specific pin configuration handlers.
- `mtk_pctrl_dt_node_to_map()` and helpers: parse child pinctrl nodes with `pinmux` arrays and optional generic pinconf properties.
- `mtk_pmxops`, `mtk_pctlops`, `mtk_confops`: pinmux, pinctrl, and pinconf operation tables registered with the core.
- `mtk_build_gpiochip()`: initializes `struct gpio_chip` callbacks and registers GPIOs.
- `mtk_paris_pinctrl_probe()`: exported common probe entry.
- `mtk_pctrl_show_one_pin()`: exported debug helper for pin state formatting.
- `mtk_paris_pinctrl_pm_ops`: EINT suspend/resume operations.

## Control Flow

Probe allocates `struct mtk_pinctrl`, reads SoC match data, maps named register bases, records DT options such as `mediatek,rsel-resistance-in-si-unit`, builds one group per pin, copies pins into the generic descriptor, registers and enables pinctrl, builds EINT support, then registers the GPIO chip. Device-tree mapping walks child nodes, parses each `pinmux` cell into pin and function numbers, validates the function against the pin descriptor's `.funcs`, creates mux maps, and optionally attaches group configs. Mux selection validates the group/function pair, finds the matching `struct mtk_func_desc`, and writes `PINCTRL_PIN_REG_MODE`. GPIO callbacks read/write direction, input, output, debounce, and IRQ mappings through `mtk_hw_get_value()`, `mtk_hw_set_value()`, and `mtk_eint_*` helpers.

## Dependencies

- Linux GPIO, pinctrl, pinmux, pinconf, module, OF, seq_file, and devm APIs.
- `dt-bindings/pinctrl/mt65xx.h` for `MTK_GET_PIN_NO` and `MTK_GET_PIN_FUNC`.
- Local headers `pinctrl-paris.h`, `mtk-eint.h`, and `pinctrl-mtk-common-v2.h`.
- SoC data must provide pins, register bases, range tables, function counts, bias/drive callbacks, and optional advanced pull/drive helpers.

## Integration Points

- Called by Paris-family MediaTek SoC platform drivers as their common probe.
- Exposes GPIO lines via gpiolib and maps GPIO IRQs through the MediaTek EINT subsystem.
- Consumes board DTS pinctrl states using `pinmux` plus generic and custom MediaTek pinconf properties.
- Provides debugfs pin state output through pinctrl core callbacks and `mtk_pctrl_show_one_pin()`.

## Risks

- `mtk_desc` is a static descriptor mutated during probe; multiple simultaneous Paris instances would share descriptor storage and need careful review.
- Function names exposed to pinctrl are generic `funcN`; validation relies on per-pin mux values in SoC tables, so DTS readability and diagnostics depend heavily on correct data.
- Advanced drive strength has two configuration paths; `PIN_CONFIG_DRIVE_STRENGTH_UA` and `mediatek,drive-strength-adv` precedence must remain consistent.
- EINT build failure is downgraded to a warning, so pinctrl/GPIO can probe while GPIO IRQ support is absent.
- Pinconf group setters apply one-pin groups; future multi-pin grouping would need semantic changes.

## Test/Build Signals

- Build with `CONFIG_PINCTRL_MEDIATEK` and representative Paris SoC drivers.
- Device-tree tests should cover valid and invalid `pinmux` cells, generic bias, input enable, slew rate, drive strength in mA and microamp modes, custom advanced properties, GPIO direction/value, debounce, and GPIO IRQ translation.
- Runtime signals include successful `devm_pinctrl_register_and_init()`, `pinctrl_enable()`, optional EINT registration, and `gpiochip_add_data()`.
