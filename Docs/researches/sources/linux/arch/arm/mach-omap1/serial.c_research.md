# Research: sources/linux/arch/arm/mach-omap1/serial.c

## Purpose
Initializes OMAP1 on-chip UARTs as `serial8250` platform devices, performs low-level UART reset/clock programming, and optionally configures serial wakeup through GPIO rerouting on OMAP16xx.

## Important APIs/data structures
- `serial_platform_data[]`: `struct plat_serial8250_port` array describing three UARTs.
- `serial_device`: platform device named `serial8250`.
- `omap_serial_init()`: maps UART MMIO, enables/configures UART clocks, and resets ports.
- `omap_serial_reset()`: programs UART mode and watermark registers.
- `omap_serial_wake_trigger()`, `omap_serial_wakeup_init()`, and helper IRQ setup for serial wake.
- Static `struct clk *` handles `uart1_ck`, `uart2_ck`, `uart3_ck`.

## Control flow
`omap_serial_init()` updates baud assumptions for OMAP15xx, ioremaps each UART, acquires and enables the matching functional clock, sets chip-specific clock rates, and resets the port for 8250 probing. Separately, `omap_init()` registers the `serial8250` platform device via `arch_initcall`. If serial wake is enabled, `omap_serial_wakeup_init()` requests GPIO-backed IRQs for active UARTs and `omap_serial_wake_trigger()` dynamically muxes RX pins between UART and GPIO roles around suspend.

## Dependencies
Depends on the 8250 serial core, GPIO descriptor APIs, local mux configuration helpers, clk framework, CPU detection, and PM hooks from `pm.h`.

## Integration points
Supplies platform data to the generic `serial8250` driver, interacts with board mux settings, and provides suspend-time assistance consumed by `pm.c`. Wakeup GPIO descriptors are requested by a generic lookup name `wakeup`, so board GPIO tables must exist elsewhere.

## Risks
UART clocks are manually managed and not released here, matching early platform code expectations but making lifecycle assumptions rigid. RX pin rerouting for wakeup is OMAP16xx-only and depends on correct mux symbols and GPIO lookup tables. Partial init failures only log errors and continue, which can leave uneven UART availability.

## Test/build signals
Runtime logs report failed `ioremap`, `clk_get`, and wake IRQ setup. Build depends on `CONFIG_OMAP_SERIAL_WAKE` for the wake path. Successful serial console/TTY registration and suspend wake via serial activity are the main operational signals.
