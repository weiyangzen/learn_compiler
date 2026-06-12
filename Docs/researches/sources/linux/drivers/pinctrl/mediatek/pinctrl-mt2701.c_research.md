# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt2701.c

## Purpose
This file supplies the legacy MediaTek common pinctrl descriptor for MT2701 and compatible MT7623 pinctrl hardware. It defines drive-strength groups, per-pin drive mappings, special pull-up/down settings, input-enable/Schmitt trigger ranges, special mux register handling, direction quirks, EINT hardware metadata, OF matching, and platform registration.

## Important APIs/Data Structures
- `struct mtk_spec_pinmux_set` and `mt2701_spec_pinmux`: list special pins whose mux mode also updates extra registers.
- `mt2701_drv_grp` and `mt2701_pin_drv`: drive-strength class definitions and pin-to-drive-register mappings.
- `mt2701_spec_pupd`: special same-register pull configuration for storage-related pins.
- `mt2701_ies_set` and `mt2701_smt_set`: input-enable and Schmitt trigger register ranges.
- `mt2701_pinctrl_data`: `struct mtk_pinctrl_devdata` passed to `mtk_pctrl_common_probe`.
- `mt2701_spec_pinmux_set()` and `mt2701_spec_dir_set()`: local quirk callbacks.

## Control Flow
During probe, the common legacy MediaTek pinctrl core receives `mt2701_pinctrl_data` from OF match data. Common code then uses the offsets and callback hooks in that descriptor for muxing, GPIO direction/data, pull configuration, drive strength, IES/SMT, and EINT setup. The special mux callback checks whether a pin appears in `mt2701_spec_pinmux` and toggles the extra bit depending on the high bit of the mux mode. The special direction callback shifts direction register addresses for pins above 175.

## Dependencies
The file depends on `pinctrl-mtk-common.h`, MT2701 pin definitions from `pinctrl-mtk-mt2701.h`, regmap writes, OF platform matching, and the EINT debounce table exported by `mtk-eint.c`.

## Integration Points
Compatible strings `mediatek,mt2701-pinctrl` and `mediatek,mt7623-pinctrl` select this descriptor. The platform driver calls `mtk_pctrl_common_probe`, and PM integration uses `mtk_eint_pm_ops`. EINT metadata exposes 169 AP EINT lines with 16 debounce-capable lines.

## Risks
The descriptor is table-heavy; incorrect register offsets or pin ranges can break only specific pins. Special mux handling depends on `(mode >> 3)`, so mode encoding must match hardware expectations. `type1_start` and `type1_end` are set beyond the listed AP EINT count and require consistency with the common core's interpretation. Direction register adjustment for pins above 175 is easy to miss in future table changes.

## Test/Build Signals
Build with `CONFIG_PINCTRL_MT2701` or `CONFIG_PINCTRL_MT7623` should compile against the legacy common core. Runtime tests should cover mux changes for special pins, storage pull settings, drive-strength programming, IES/SMT toggles, GPIO direction for pins above and below 175, EINT IRQ mapping, debounce programming from `debounce_time_mt2701`, and suspend/resume wake handling.
