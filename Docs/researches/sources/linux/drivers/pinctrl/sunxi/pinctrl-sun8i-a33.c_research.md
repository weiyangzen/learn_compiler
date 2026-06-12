# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun8i-a33.c

## Purpose

This file describes the main pin controller for the Allwinner Sun8i A33. It is a static pin/function database for the implemented banks PB through PH, omitting absent PA pins.

## Important APIs/Data Structures

`sun8i_a33_pins` contains 95 pin descriptors. Function strings include GPIO, CSI, LCD0, LVDS0, MMC, NAND, I2C, I2S, AIF2, JTAG, SPI, UART, and PWM. `sun8i_a33_pinctrl_irq_bank_map` maps the two IRQ banks to hardware banks PB and PC via `{ 1, 2 }`.

`sun8i_a33_pinctrl_data` provides the table, pin count, two IRQ banks, the IRQ bank map, and `disable_strict_mode = true`.

## Control Flow

OF matching on `allwinner,sun8i-a33-pinctrl` invokes `sun8i_a33_pinctrl_probe()`. Probe calls `sunxi_pinctrl_init()`, which registers the static descriptor with the shared Sunxi pinctrl, GPIO, and IRQ implementation.

## Dependencies

The file depends on the common Sunxi pinctrl header for macros and descriptor interpretation, plus Linux OF/platform-device/pinctrl headers. IRQ mapping relies on the common core honoring `.irq_bank_map`.

## Integration Points

The driver is the DT pinctrl provider for A33 board peripherals. The explicit IRQ bank map is important because the IRQ-capable banks are not zero-based in the populated pin array. Display, camera, storage, audio, serial, and bus device nodes depend on the function strings present here.

## Risks

The bank map is a key correctness point: if PB/PC are not mapped as `{ 1, 2 }`, GPIO interrupts can be associated with the wrong bank. Missing PA is another source of off-by-one mistakes. As with other static SoC tables, mux values and function names must exactly match hardware and DT bindings.

## Test/Build Signals

There are no local tests. Build coverage is clean compilation with the shared Sunxi core. Runtime signals include successful binding for `allwinner,sun8i-a33-pinctrl`, correct IRQ operation on PB/PC pins, and successful pinctrl state selection for A33 device-tree users.
