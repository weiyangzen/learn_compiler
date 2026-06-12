# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun6i-a31.c

## Purpose

This file describes the main pin controller for Allwinner Sun6i A31 and A31s SoCs. It provides the static pin/function database for banks PA through PH and selects variant-specific entries at probe time.

## Important APIs/Data Structures

The variant flags `PINCTRL_SUN6I_A31` and `PINCTRL_SUN6I_A31S` distinguish functions present on only one member of the family. `sun6i_a31_pins` contains 165 pin descriptors across PA-PH. The table uses Sunxi macros to describe GPIO input/output, peripheral mux values, IRQ-bank mappings, and variant-gated functions.

`sun6i_a31_pinctrl_data` points to the table, sets `npins`, declares four IRQ banks, and disables strict mode. The match table maps `allwinner,sun6i-a31-pinctrl` and `allwinner,sun6i-a31s-pinctrl` to the relevant variant flag.

## Control Flow

When a compatible node is probed, `sun6i_a31_pinctrl_probe()` retrieves match data with `of_device_get_match_data()` and calls `sunxi_pinctrl_init_with_flags()`. The common core consumes the descriptor, filters variant-gated functions, and registers pinctrl/GPIO/IRQ services.

## Dependencies

The file depends on Linux OF/platform-device support and the shared Sunxi pinctrl header for table macros, IRQ-bank helpers, and initializer APIs. Its data is meaningful only with the common Sunxi core that interprets mux values and variant masks.

## Integration Points

The pin table exposes major A31 peripherals, including GMAC, LCD0/LCD1, LVDS, CSI, MMC, NAND, I2C, I2S, JTAG, SPDIF, SPI, TS, USB, UARTs, PWM, clock outputs, and DMIC. DT pin groups for board devices integrate by referencing these function strings and the corresponding pin names.

## Risks

The file is large and heavily multiplexed, so table errors can affect unrelated devices sharing a bank. Variant-gated LCD and peripheral functions must match A31 versus A31s hardware. IRQ bank and mux data are embedded throughout the table; incorrect bank numbers or EINT line values break GPIO interrupt consumers. Disabled strict mode reduces conflict checking.

## Test/Build Signals

There are no file-local tests. Build signals are successful compilation and valid macro expansion for all pin descriptors. Runtime signals include successful binding for both compatible strings, correct variant filtering, working GPIO interrupts across four banks, and board DT pinctrl states resolving without unknown pin or function errors.
