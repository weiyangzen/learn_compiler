# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-moore.c

## Purpose
This file implements the shared MediaTek Moore pinctrl core for SoCs using the generic device-tree pinctrl binding. It provides generic group/function registration, pinmux callbacks, pinconf callbacks, GPIO chip registration, and optional EINT integration over the common v2 MediaTek register helpers.

## Important APIs/Data Structures
- `mtk_moore_pinctrl_probe()`: exported probe helper for Moore-based SoC drivers.
- `mtk_custom_bindings`: custom pinconf bindings for `mediatek,tdsel`, `mediatek,rdsel`, `mediatek,pull-up-adv`, and `mediatek,pull-down-adv`.
- `mtk_pctlops`, `mtk_pmxops`, `mtk_confops`: pinctrl, pinmux, and pinconf operation tables.
- GPIO callbacks: `mtk_gpio_get`, `mtk_gpio_set`, `mtk_gpio_direction_output`, `mtk_gpio_to_irq`, and `mtk_gpio_set_config`.
- Build helpers: `mtk_build_groups`, `mtk_build_functions`, and `mtk_build_gpiochip`.

## Control Flow
Probe allocates `struct mtk_pinctrl`, maps named register bases from the SoC descriptor, copies pin descriptors into a pinctrl-core format, registers and initializes pinctrl, adds generic groups/functions, enables pinctrl so hogs can be claimed, attempts to build EINT support, and finally registers a GPIO chip. Pinmux set iterates each pin in a group and writes the per-pin mode from group data. Pinconf get/set dispatches generic and MediaTek custom parameters through common register helpers or SoC-specific callback hooks. GPIO `to_irq` and debounce configuration call into the EINT helper when available.

## Dependencies
The core depends on generic pinctrl groups/functions, generic pinconf parsing, gpiolib, pinctrl GPIO helpers, `pinctrl-mtk-common-v2.h`, and `mtk-eint.h`. SoC descriptors must provide pins, groups, functions, base names, GPIO mux mode, and optional bias/drive/advanced-pull callbacks.

## Integration Points
Moore SoC drivers call `mtk_moore_pinctrl_probe()` with their `struct mtk_pin_soc`. Device-tree pinctrl nodes are parsed by `pinconf_generic_dt_node_to_map_all`. EINT is integrated through `mtk_build_eint()`, and the GPIO chip is registered after pinctrl enable so GPIO ranges and hogs are consistent.

## Risks
The shared descriptor `mtk_desc` is static and updated during probe, so concurrent instances would need careful review. Unsupported SoC callback hooks cause `-ENOTSUPP` for affected pinconf operations. GPIO IRQ and debounce features depend on valid EINT data in the SoC pin descriptors. The visible source contains a duplicated `default:` token in `mtk_pinconf_get`, which should be verified by compilation.

## Test/Build Signals
Build with `CONFIG_PINCTRL_MTK_MOORE` and one Moore SoC driver enabled. Runtime validation should include pinctrl state parsing, group muxing, GPIO request/free, input/output direction, value get/set, GPIO-to-IRQ translation, input debounce through EINT, custom tdsel/rdsel/advanced pull settings, and fallback behavior for nodes without `gpio-ranges`.
