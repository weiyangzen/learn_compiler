# Research: sources/linux/drivers/leds/leds-mt6323.c

## Purpose
This file implements LED and WLED support for Mediatek MT6323-family PMICs, including MT6323, MT6331, and MT6332 variants. It controls ISINK LEDs with brightness and hardware blink, and WLED channel pairs with enable-only brightness semantics.

## Important APIs/Data Structures
`struct mt6323_regs` describes variant register layouts; `struct mt6323_hwspec` describes brightness, period, and LED/WLED counts; `struct mt6323_data` ties both together. `struct mt6323_leds` owns the parent MT6397 regmap and per-LED pointers. `mt6323_led_set_brightness()`, `mt6323_led_set_blink()`, and `mt6323_get_led_hw_brightness()` handle ISINK LEDs. `mt6323_wled_set_brightness()` and `mt6323_get_wled_brightness()` handle WLEDs.

## Control Flow
Probe gets match data, enables the shared 32 kHz LED clock, iterates child nodes, validates `reg`, allocates LED state, decides WLED mode from `mediatek,is-wled`, applies default state, and registers each LED. ISINK brightness transitions enable clocks/channel on first nonzero brightness, update current for nonzero changes, and disable channel/clock at zero. Blink computes period and duty register values. WLED on/off toggles three shared WLED clocks and two adjacent enable bits.

## Dependencies
The driver depends on the MT6397/MT6323 MFD regmap, OF child-node properties, platform device matching, LED class APIs, and regmap bit helpers.

## Integration Points
OF compatibles `mediatek,mt6323-led`, `mediatek,mt6331-led`, and `mediatek,mt6332-led` select register/spec data. Child `reg` selects LED index and optional `mediatek,is-wled` changes callback set.

## Risks
The remove loop iterates `for (i = 0; leds->led[i]; i++)`, which stops at the first hole and may skip later registered LEDs if DT indices are sparse. Removal always calls `mt6323_led_hw_off()`, even for WLED entries that normally use `mtk_wled_hw_off()`. Brightness hardware programming uses `brightness - 1`, so zero must not reach `mt6323_led_hw_brightness()`.

## Test/Build Signals
Build integration uses `module_platform_driver(mt6323_led_driver)` and OF tables. Runtime signals include clock/register update failures, invalid `reg`, default-state application failure, LED registration errors, and PMIC regmap access errors.
