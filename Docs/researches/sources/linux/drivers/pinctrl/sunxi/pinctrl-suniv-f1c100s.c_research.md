# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-suniv-f1c100s.c

## Purpose

This file describes the pin controller for the Allwinner Suniv F1C100s. It provides a compact static table for 53 pins across PA through PF and registers the platform driver.

## Important APIs/Data Structures

`suniv_f1c100s_pins` contains the pin descriptors. Function strings include GPIO, LCD, CSI, DRAM, MMC0/1, I2C0-2, I2S, IR/IR0, JTAG, RTP, RSB, SPDIF, SPI0/1, UART0-2, PWM0/1, debug, and clock outputs. `suniv_f1c100s_pinctrl_data` points to this array, sets `npins`, and declares three IRQ banks.

The OF match table binds `allwinner,suniv-f1c100s-pinctrl`.

## Control Flow

When the compatible node is matched, `suniv_pinctrl_probe()` calls `sunxi_pinctrl_init()` with the descriptor. The common Sunxi core performs registration for muxing, GPIO, and IRQ behavior.

## Dependencies

The file depends on `pinctrl-sunxi.h` for descriptor macros and the shared initializer. Linux platform-device, OF, init, and pinctrl headers provide the driver framework.

## Integration Points

This controller is the pinctrl provider for F1C100s board DTs. Because this SoC is small, many pins have dense multiplexing among display, camera, memory, storage, serial, and audio-style functions. IRQ-capable pins integrate with the common Sunxi GPIO IRQ support through the three-bank declaration and table annotations.

## Risks

Dense multiplexing on a small pin count means a single function-name or mux-value error can affect mutually exclusive board designs. DRAM and debug-related function entries are especially hardware-sensitive. The descriptor does not disable strict mode, so resource conflicts may be rejected depending on common-core behavior.

## Test/Build Signals

There are no local tests. Signals are successful compilation, binding to `allwinner,suniv-f1c100s-pinctrl`, expected DT pinctrl state resolution for small-board configurations, and GPIO interrupt testing across advertised IRQ banks.
