# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun8i-a83t.c

## Purpose

This file describes the main pin controller for the Allwinner Sun8i A83T. It provides the static mux table for banks PB through PH and registers the platform driver for the main controller.

## Important APIs/Data Structures

`sun8i_a83t_pins` contains 107 static pin descriptors. Exposed function strings include GPIO, GMAC, HDMI, CCIR/CSI, LCD0, LVDS0, MMC, NAND, I2C, I2S, TDM, SPDIF, JTAG, SPI, UART, and PWM. `sun8i_a83t_pinctrl_data` points to the array, sets the pin count, and declares three IRQ banks.

The OF match table contains `allwinner,sun8i-a83t-pinctrl`.

## Control Flow

The kernel platform bus matches the compatible string and calls `sun8i_a83t_pinctrl_probe()`. Probe calls `sunxi_pinctrl_init()`, leaving table parsing, GPIO registration, mux operation registration, and IRQ setup to the shared Sunxi implementation.

## Dependencies

This file depends on the common Sunxi pinctrl API and macros in `pinctrl-sunxi.h`, along with Linux OF, platform-device, init, and pinctrl headers. It assumes the shared core knows how to interpret IRQ functions embedded in the table and the three-bank IRQ count.

## Integration Points

The table is the function namespace used by A83T board DT pinctrl states. Display, networking, camera, audio, storage, and serial controllers integrate through these function names and mux values. The separate A83T R-controller file handles PL-bank special pins.

## Risks

Because the implemented banks start at PB, bank numbering and any IRQ-bank assumptions must remain consistent with the shared core. Incorrect mux values can cause hard-to-diagnose peripheral failures. The absence of `disable_strict_mode` means conflict behavior may differ from older Sunxi tables that allow overlapping claims.

## Test/Build Signals

There are no local tests. Signals are clean compilation, successful probe for `allwinner,sun8i-a83t-pinctrl`, valid DT pinctrl state resolution for board devices, and successful GPIO interrupt tests across the declared IRQ banks.
