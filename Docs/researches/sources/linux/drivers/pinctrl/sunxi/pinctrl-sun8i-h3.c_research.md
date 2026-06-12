# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun8i-h3.c

## Purpose

This file describes the main pin controller for the Allwinner Sun8i H3. It statically declares mux options for 94 pins across banks PA, PC, PD, PE, PF, and PG.

## Important APIs/Data Structures

`sun8i_h3_pins` is the central static pin descriptor table. Function strings include GPIO, EMAC, CSI, DI, TS, MMC, NAND, I2C, I2S, SPDIF, SIM, JTAG, SPI, UART, and PWM. `sun8i_h3_pinctrl_data` sets the table, pin count, two IRQ banks, `irq_read_needs_mux = true`, and `disable_strict_mode = true`.

## Control Flow

The platform driver matches `allwinner,sun8i-h3-pinctrl`. `sun8i_h3_pinctrl_probe()` calls `sunxi_pinctrl_init()` with the descriptor. The common Sunxi implementation registers pinctrl operations, GPIO ranges, and IRQ support from the table.

## Dependencies

The file depends on Linux OF/platform-driver and pinctrl headers plus `pinctrl-sunxi.h`. The common core must honor `irq_read_needs_mux` and the disabled strict-mode setting.

## Integration Points

This is the pinctrl provider used by H3 board DT nodes for main-bank peripherals. The H3 R-controller is separate for PL pins. The function names in this table are the contract for peripheral pinctrl states, especially storage, networking, display/camera, audio, and serial devices.

## Risks

The H3 table skips some banks, so bank numbering must remain aligned with Sunxi global pin numbers. IRQ read behavior depends on the mux state, making incorrect `irq_read_needs_mux` settings risky. As with other static pin tables, mux-value or EINT annotation mistakes become runtime hardware failures rather than compile errors.

## Test/Build Signals

There are no local tests. Useful signals are clean compilation, successful binding for `allwinner,sun8i-h3-pinctrl`, successful DT pinctrl resolution for H3 board devices, and GPIO interrupt tests for both declared IRQ banks.
