# Research: sources/linux/arch/arm/mach-at91/pm.c

## Purpose
- Implements platform power-management policy, wakeup-source handling, and suspend/resume handoff for this ARM SoC family.

## Important APIs/Data Structures
- Key C entry points include soc_pm, at91_pm_valid_state, at91_pm_config_ws, at91_sama5d2_config_pmc_ws, at91_sam9x60_config_pmc_ws, at91_pm_eth_quirk_is_valid, at91_pm_config_quirks, at91_pm_begin, at91_pm_verify_clocks, at91_suspend_entering_slow_clock.
- Important file-local types include struct at91_pm_bu, struct at91_pm_sfrbu_regs, enum at91_pm_eth_clk, enum at91_pm_eth, struct at91_pm_quirk_eth, struct device, struct device_node, struct clk_bulk_data, struct at91_pm_quirks, struct at91_soc_pm.
- Exports visible symbols such as EXPORT_SYMBOL(at91_suspend_entering_slow_clock);.
- Compatibility matching is driven by device-tree strings such as { .compatible = "atmel,sama5d2-gem",		.data = &ws_info[0] }; { .compatible = "atmel,sama5d2-rtc",		.data = &ws_info[1] }; { .compatible = "atmel,sama5d3-udc",		.data = &ws_info[2] }; { .compatible = "atmel,at91rm9200-ohci",	.data = &ws_info[2] }; { .compatible = "usb-ohci",			.data = &ws_info[2] }; { .compatible = "atmel,at91sam9g45-ehci",	.data = &ws_info[2] }.

## Control Flow
- The main path validates suspend state, configures wakeup sources and SoC quirks, prepares SRAM or secure-world state when needed, enters low-power mode, and restores clocks and policy on return.

## Dependencies
- Direct dependencies include linux/genalloc.h, linux/io.h, linux/of_address.h, linux/of.h, linux/of_fdt.h, linux/of_platform.h, linux/platform_device.h, linux/parser.h, linux/suspend.h, linux/clk.h, linux/clk/at91_pmc.h, linux/platform_data/atmel.h.
- Couples tightly to `pm.h`, `pm_suspend.S`, AT91 PMC/SHDWC register definitions, generated offset headers, SRAM allocation, and optional secure-world helpers from `sam_secure.c`.

## Integration Points
- Connects generic Linux suspend entry with platform-specific clock, DDR, SRAM, wakeup-source, and secure-world machinery.

## Risks
- This file mixes DT policy, wakeup-source programming, SRAM-resident suspend code, DDR controller handling, and secure-world coordination, so regressions can manifest as resume hangs or wakeup-source loss.

## Test/Build Signals
- Compile-time behavior depends on symbols such as CONFIG_PM_SLEEP, CONFIG_SOC_SAMA7D65, CONFIG_SOC_SAMA5D2, CONFIG_SOC_SAMA7G5, CONFIG_SOC_AT91RM9200, CONFIG_SOC_SAM9X60, CONFIG_SOC_SAM9X7, CONFIG_SOC_AT91SAM9, CONFIG_SOC_SAMA5, CONFIG_ATMEL_SECURE_PM.
- PM build signals include `suspend_set_ops()`, generated offset usage, and Makefile linkage against any companion assembly suspend object.
