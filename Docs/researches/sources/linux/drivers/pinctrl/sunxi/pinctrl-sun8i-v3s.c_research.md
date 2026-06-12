# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun8i-v3s.c

## Purpose

This file describes the pin controller for Allwinner Sun8i V3 and V3s variants. It provides a shared static table with variant-gated entries and registers the platform driver for both compatible strings.

## Important APIs/Data Structures

The flags `PINCTRL_SUN8I_V3` and `PINCTRL_SUN8I_V3S` distinguish V3-only and V3s-only functions. `sun8i_v3s_pins` contains 93 descriptors across PB through PG, using `SUNXI_PIN_VARIANT` and `SUNXI_FUNCTION_VARIANT` where needed. Function strings include GPIO, CSI, MIPI CSI, EMAC, LCD/LVDS, MMC, I2C, I2S, JTAG, SPI, UART, and PWM.

`sun8i_v3s_pinctrl_irq_bank_map` maps two IRQ banks to hardware banks PB and PC. `sun8i_v3s_pinctrl_data` declares two IRQ banks, that map, and `irq_read_needs_mux = true`.

## Control Flow

The match table maps `allwinner,sun8i-v3-pinctrl` and `allwinner,sun8i-v3s-pinctrl` to variant flags. Probe reads match data and calls `sunxi_pinctrl_init_with_flags()`, allowing the common core to filter variant-specific entries before registration.

## Dependencies

The file depends on the shared Sunxi pinctrl macros and initializer, Linux OF match-data support, and platform-driver infrastructure. IRQ mapping depends on shared-core support for `.irq_bank_map`.

## Integration Points

Board DT pinctrl states integrate through function names and pin names in this table. The variant mechanism is the integration point that lets one source file support V3 and V3s without exposing unsupported functions to either SoC.

## Risks

The nonzero IRQ-bank map and variant gating are the highest-risk fields. Mistakes can route interrupts to the wrong bank or expose unavailable V3/V3s muxes. The descriptor does not set `disable_strict_mode`, so DTs depending on relaxed overlap handling may behave differently from some older Sunxi SoCs.

## Test/Build Signals

There are no local tests. Build signals are valid compilation and match-data casts. Runtime signals are successful binding for both compatible strings, expected function filtering per variant, correct PB/PC interrupt behavior, and pinctrl state resolution for camera, display, storage, and serial users.
