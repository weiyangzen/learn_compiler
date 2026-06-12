# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt7623.c

## Purpose

This file implements the MT7623 Moore-style pin controller description. It provides pin descriptors, register field maps, pin groups, function groupings, EINT hardware metadata, a bonding-constraint workaround, and platform-driver registration for `mediatek,mt7623-moore-pinctrl`.

## Important APIs/Data Structures

- `PIN_FIELD15()`, `PIN_FIELD16()`, and `PINS_FIELD16()` specialize `PIN_FIELD_CALC()` for MT7623's 15-bit and 16-bit register packing.
- `MT7623_PIN()` wraps `MTK_PIN()` with per-pin EINT numbers and per-pin drive groups.
- `mt7623_pin_*_range[]` arrays cover mode, direction, input, output, IES, SMT, pull enable, pull select, drive, TDSEL, PUPD, R0, and R1 fields. The PUPD/R0/R1 tables focus on MSDC pin families.
- `mt7623_reg_cals[]` connects those ranges to `PINCTRL_PIN_REG_*` IDs.
- `mt7623_pins[]` describes a large pin set including PWRAP, SPI, audio/I2S/PCM, NAND, I2C, UART, MSDC, HDMI, display, external SDIO, Ethernet, and bond-related pins.
- `mt7623_groups[]` contains 160 pin groups, and `mt7623_functions[]` exposes 21 functions such as audio clock, display PWM, Ethernet, HDMI, I2C, I2S, MSDC, NAND, OTG, PCIe, PCM, PWM, SPI, SPDIF, UART, and watchdog.
- `mt7623_eint_hw` uses six ports, application EINT count 169, debounce count 20, and `debounce_time_mt2701`.
- `mt7623_data` supplies rev1 bias/drive callbacks and advanced pull callbacks to the common Moore core.
- `mt7623_bonding_disable()` clears PCIE, I2S, and MSDC0E bonding constraints using `mtk_rmw()`.

## Control Flow

`arch_initcall(mtk_pinctrl_init)` registers the platform driver. When a matching platform device is probed, `mt7623_pinctrl_probe()` first calls `mtk_moore_pinctrl_probe(pdev, &mt7623_data)`. If that succeeds, it calls `mt7623_bonding_disable()` so mux modes above 8 can be selected on specific bonded pins.

## Dependencies

The direct dependency is `pinctrl-moore.h`. The bonding workaround depends on the Moore core having stored `struct mtk_pinctrl` as platform driver data before `mt7623_bonding_disable()` reads it with `platform_get_drvdata()`. Register access uses the default MediaTek base-name set through `mtk_default_register_base_names`.

## Integration Points

Device-tree users bind with `mediatek,mt7623-moore-pinctrl` and select function/group pairs defined by the arrays. The pinconf path uses rev1 bias and drive helpers plus advanced pull helpers for PUPD/R0/R1-style pulls. EINT integration is bounded by `ap_num = 169`, even though the descriptor table contains non-EINT pins above that range.

## Risks

The file has dense register tables and many overlapping peripheral alternatives, so off-by-one pin ranges or duplicate group names can silently misconfigure muxing. The bonding-disable sequence is probe-order sensitive: it assumes `mtk_moore_pinctrl_probe()` succeeded and initialized private data. Because only certain pins have high mux modes, removing or changing the bonding writes could break PCIe, I2S, or MSDC0E selections that need those modes. Some descriptor pins use `EINT_NA`, so callers must not assume all listed pins are interrupt-capable.

## Test/Build Signals

Static build checks validate that every group/function symbol referenced in the arrays exists and that the Moore callbacks are available. Runtime validation should include driver binding, muxing high-mode PCIe/I2S/MSDC0E groups after bonding disable, GPIO direction and data operations, pinconf pull/drive changes on MSDC pins, and EINT operation within the configured 169 interrupt inputs.
