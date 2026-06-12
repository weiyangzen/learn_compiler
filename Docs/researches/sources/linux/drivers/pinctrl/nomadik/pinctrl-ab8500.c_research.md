# Research: sources/linux/drivers/pinctrl/nomadik/pinctrl-ab8500.c

## Purpose

This file provides AB8500-specific pin, group, function, alternate-function, GPIO range, and IRQ cluster data for the common ABx500 pinctrl/GPIO driver. It does not register a driver itself; it exposes `abx500_pinctrl_ab8500_init()` so the common probe can select this SoC data for `stericsson,ab8500-gpio`.

## Important APIs/data structures

- `AB8500_PIN_*` macros define local pin numbers, with GPIO holes at 5 and 33.
- `ab8500_pins[]` lists pinctrl pin descriptors with GPIO number and ball-name strings.
- `ab8500_pinranges[]` maps GPIO-capable ranges to the altsetting that enables GPIO for that range.
- `ab8500_groups[]` defines default, Alt A, Alt B, and Alt C pin groups and their required `ABX500_*` altsetting.
- `ab8500_functions[]` maps function names such as `sysclkreq`, `ycbcr`, `gpio`, `pwmout`, `adi1`, `usbuicc`, `dmic`, `apespi`, and `usbvdat` to valid groups.
- `ab8500_alternate_functions[]` maps each GPIO number to GPIOSEL and ALTFUN bits plus variant-specific encoding values.
- `ab8500_gpio_irq_cluster[]` describes interrupt-capable GPIO clusters.
- `ab8500_soc` packages all data into `struct abx500_pinctrl_soc_data`.

## Control flow

When the common ABx500 probe sees the AB8500 compatible and this file is built, it calls `abx500_pinctrl_ab8500_init(&pct->soc)`. That function returns `&ab8500_soc`. The common driver then computes GPIO count from `ab8500_pinranges[]`, registers a gpiochip, registers pinctrl with `ab8500_pins[]`, and uses the groups/functions/alternate table to service mux and GPIO requests.

## Dependencies

The file depends on Linux pinctrl descriptors, AB8500 interrupt constants from `<linux/mfd/abx500/ab8500.h>`, and shared ABx500 types/macros from `pinctrl-abx500.h`. It is compiled when `CONFIG_PINCTRL_AB8500` is enabled.

## Integration points

Its data is consumed entirely by `pinctrl-abx500.c`. The group names are referenced by DT `groups` properties under ABx500 pinctrl states, and function names are referenced by DT `function` properties. GPIO IRQ mapping uses AB8500 MFD IRQ domain numbers such as `AB8500_INT_GPIO6R`.

## Risks

The GPIO numbering includes holes, so range definitions must stay aligned with pin descriptors and alternate-function table indexes. Some GPIO ranges require `ABX500_DEFAULT` for GPIO while others require `ABX500_ALT_A`, making `ab8500_pinranges[]` critical for correct GPIO requests. ALTFUN encodings are nonuniform and table-driven; mistakes can select the wrong physical function. IRQ clusters are discontiguous and must match MFD interrupt numbering.

## Test/build signals

Build signals include successful linkage of `abx500_pinctrl_ab8500_init()` and all AB8500 interrupt constants. Runtime signals include valid SoC data after common probe, gpiochip `ngpio` covering GPIO1-GPIO42 including holes, correct muxing for default/Alt A/B/C groups, valid `gpio_to_irq()` results for GPIO6-13, GPIO24-25, and GPIO36-41, and DT group/function names matching the table.
