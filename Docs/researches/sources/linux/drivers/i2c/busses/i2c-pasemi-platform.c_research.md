# Research: sources/linux/drivers/i2c/busses/i2c-pasemi-platform.c

## Purpose

This file is the platform-device wrapper for the PA Semi/PWRficient SMBus controller as used on Apple SoCs. It binds Open Firmware nodes such as `apple,t8103-i2c` and `apple,i2c`, maps the controller registers, derives the SMBus clock divider from the reference clock and `clock-frequency`, and then delegates the actual adapter and transfer implementation to the shared PASemi core.

## Important APIs and Data Structures

`struct pasemi_platform_i2c_data` embeds the shared `struct pasemi_smbus` from `i2c-pasemi-core.h` and stores the enabled reference clock. `pasemi_platform_i2c_calc_clk_div()` is the only local hardware policy: it reads `clk_get_rate()`, calculates `smbus.clk_div = DIV_ROUND_UP(clk_rate, 16 * frequency)`, and rejects dividers outside the 4..0xff range.

The file exposes a `platform_driver` named `i2c-apple`. It uses managed APIs for allocation, MMIO mapping, clock enable, and interrupt registration. It calls the shared `pasemi_i2c_common_probe()` and optionally registers `pasemi_irq_handler` when `devm_request_irq()` succeeds.

## Control Flow

Probe allocates driver data, points `smbus->dev` at the platform device, maps resource 0, reads `clock-frequency` with a fallback to standard-mode 100 kHz, enables the unnamed reference clock, and validates the divider. It assigns the adapter OF node, invokes `pasemi_i2c_common_probe()`, then requests the platform IRQ. IRQ setup is intentionally non-fatal: if requesting the IRQ fails, the adapter remains registered and `smbus->use_irq` is left unset so the common code can use its non-IRQ path.

Remove is empty because all resources in this wrapper are devm-managed and adapter lifetime is handled by the common PASemi probe path.

## Dependencies

The driver depends on the platform bus, OF matching, the Linux I2C core, MMIO helpers, clocks, and the local PASemi common header. The common file supplies the `pasemi_smbus` layout, adapter operations, interrupt handler, and core probe logic.

## Integration Points

Device-tree supplies the compatible string, register range, IRQ, reference clock, and optional `clock-frequency`. The wrapper publishes the OF node to `smbus->adapter.dev.of_node`, so child I2C devices can be discovered by the I2C core. Runtime transfer behavior is integrated through `pasemi_i2c_common_probe()` and the `pasemi_irq_handler` callback.

## Risks

Clock divider validation is strict; incorrect clock-tree rates or `clock-frequency` values can make probe fail with "too fast" or "too slow". IRQ request failure silently falls back rather than failing probe, which is useful but can hide interrupt wiring issues unless logs are checked. The empty remove relies on the common code and devm resources being complete; future non-devm additions would need explicit teardown.

## Test and Build Signals

Build coverage should compile this file with the PASemi common implementation and verify `i2c-pasemi-core.h` declarations still match. Probe-time smoke signals are successful `platform_driver` binding to `i2c-apple`, `pasemi_i2c_common_probe()` success, correct adapter creation under the OF node, and either successful IRQ request or intentional polling fallback. Runtime testing should exercise standard-mode transfers at the configured bus frequency and check divider-boundary error handling.
