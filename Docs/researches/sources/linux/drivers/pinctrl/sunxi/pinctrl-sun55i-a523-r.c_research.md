# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun55i-a523-r.c

## Purpose
This file describes the R-PIO pin controller for the Allwinner A523 using the newer device-tree generated pin-table path. Unlike older R-PIO files, it does not hand-write every `SUNXI_PIN()` entry.

## Important APIs/Data Structures
`a523_r_nr_bank_pins` declares two banks, PL with 14 pins and PM with 6 pins. `a523_r_irq_bank_map` maps IRQ banks `{ 0, 1 }`, and `a523_r_irq_bank_muxes` states that both PL and PM use mux value 14 for IRQ mode. `a523_r_pinctrl_data` sets IRQ bank count/map, `irq_read_needs_mux = true`, `BIAS_VOLTAGE_PIO_POW_MODE_SEL`, and `.pin_base = PL_BASE`.

## Control Flow
`a523_r_pinctrl_probe()` calls `sunxi_pinctrl_dt_table_init()` with bank pin counts, IRQ mux values, the descriptor, and `SUNXI_PINCTRL_NEW_REG_LAYOUT`. That helper builds or completes the pin table from device-tree-oriented metadata before registering with the common Sunxi core. The driver matches `allwinner,sun55i-a523-r-pinctrl` and registers via `builtin_platform_driver()`.

## Dependencies
The source depends on `pinctrl-sunxi.h` for the DT-table initializer and descriptor fields, plus Linux module, platform-device, OF, OF-device, and pinctrl headers. It depends more heavily on the common Sunxi DT table machinery than the hand-authored descriptor files.

## Integration Points
The driver binds to the A523 R-PIO node and exposes PL/PM pins for always-on pinctrl, GPIO, and external interrupt consumers. Its generated-table approach integrates with new-register-layout SoCs and avoids duplicating repetitive GPIO-only pin descriptors locally.

## Risks
Bank pin counts and IRQ mux values are compact but critical; an incorrect count shifts or drops generated pins, while a wrong IRQ mux value breaks interrupt mode selection. Since pins are generated rather than explicitly listed, review must include the initializer contract in the common code when changing this file. `irq_read_needs_mux` makes interrupt reads sensitive to mux state.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN55I_A523_R` compiling `pinctrl-sun55i-a523-r.o`. Runtime signals include binding to the A523 R-PIO compatible, generated PL0-PL13 and PM0-PM5 pins appearing as expected, working IRQ muxing with value 14, and correct IO-bias behavior under the new register layout.
