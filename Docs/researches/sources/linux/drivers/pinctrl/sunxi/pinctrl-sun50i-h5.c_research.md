# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun50i-h5.c

## Purpose
This file describes the main PIO pin controller for the Allwinner H5. It includes compatibility handling for older device trees that omitted the PG-bank interrupt.

## Important APIs/Data Structures
`sun50i_h5_pins` covers PA0-PA21, PC0-PC16, PD0-PD17, PE0-PE15, PF0-PF6, and PG0-PG13. Functions include GPIO, MMC, NAND, SPI, UART, I2C, I2S, SPDIF, EMAC, CSI, TS, SIM, PWM, DI, JTAG, and banked EINT mappings. Two descriptors share the same pin table: `sun50i_h5_pinctrl_data_broken` has `.irq_banks = 2`, while `sun50i_h5_pinctrl_data` has `.irq_banks = 3`. Both set `irq_read_needs_mux = true` and `disable_strict_mode = true`.

## Control Flow
`sun50i_h5_pinctrl_probe()` calls `platform_irq_count()`. If the platform exposes two IRQs, it warns that the device tree lacks the PG-bank IRQ and initializes with the broken descriptor. If it exposes three IRQs, it initializes with the full descriptor. Any other IRQ count returns `-EINVAL`. The driver matches `allwinner,sun50i-h5-pinctrl` and registers as built-in.

## Dependencies
The file depends on `pinctrl-sunxi.h` and Linux platform, OF, module, and pinctrl headers. It also uses `platform_irq_count()` and `dev_warn()`/`dev_err_probe()` behavior from the platform/device core.

## Integration Points
It binds to the H5 PIO node and exposes pin states to storage, networking, camera, transport stream, audio, serial bus, and GPIO consumers. The probe-time IRQ-count branch integrates with both old and corrected H5 device-tree descriptions.

## Risks
The compatibility path intentionally supports broken device trees but leaves PG-bank IRQs unavailable with only two IRQ resources. Disabling strict mode can mask pin ownership conflicts. The probe rejects unexpected IRQ counts, so DTS changes to interrupt resources must match one of the two supported layouts.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN50I_H5` compiling `pinctrl-sun50i-h5.o`. Runtime signals include either clean three-IRQ initialization or explicit warnings for the two-IRQ legacy path. Functional tests should cover PG EINT behavior on corrected device trees, plus common H5 muxes such as MMC, UART, SPI, I2C, EMAC, CSI, and audio pins.
