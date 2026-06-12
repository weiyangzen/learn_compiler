# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun9i-a80-r.c

## Purpose

This file registers the reduced/special pin controller for the Allwinner Sun9i A80. It covers PL, PM, and PN banks used for low-power and special peripherals.

## Important APIs/Data Structures

`sun9i_a80_r_pins` contains 25 descriptors across PL-PN. Functions include GPIO, secure UART, secure I2C0/1, secure RSB, secure JTAG, secure CIR receive, secure I2S0/1, secure PS2, 1-wire, and banked IRQ functions. `sun9i_a80_r_pinctrl_data` sets `pin_base = PL_BASE`, declares two IRQ banks, disables strict mode, and selects `BIAS_VOLTAGE_GRP_CONFIG` for IO bias handling.

## Control Flow

The platform driver matches `allwinner,sun9i-a80-r-pinctrl`. Probe calls `sunxi_pinctrl_init()` with the static descriptor, and the common Sunxi core registers pinctrl, GPIO, IRQ, and bias behavior.

## Dependencies

The file depends on `pinctrl-sunxi.h` for PL base numbering, descriptor macros, bias variant constants, and shared initialization. Linux OF and platform-driver headers provide probe and matching.

## Integration Points

This controller is the DT provider for A80 low-power banks and complements the main A80 controller. The bias variant integrates with shared Sunxi pin configuration code for group voltage configuration. IRQ-bank declarations expose PL/PM/PN interrupt-capable pins through the common IRQ path.

## Risks

PL-PN base numbering, IRQ bank numbering, and IO-bias variant selection must match hardware. A wrong bias variant can affect electrical configuration rather than just mux selection. Disabled strict mode follows the pattern of many older Sunxi controllers but weakens conflict detection.

## Test/Build Signals

There are no local tests. Build signals are successful compilation with bias constants and shared core declarations. Runtime signals are successful binding to `allwinner,sun9i-a80-r-pinctrl`, working secure peripheral muxes, correct GPIO interrupt delivery, and expected pin bias behavior.
