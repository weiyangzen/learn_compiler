# Research: sources/linux/drivers/watchdog/imgpdc_wdt.c

## Purpose
Driver for the Imagination Technologies PowerDown Controller watchdog. It manages a coarse power-of-two hardware timeout, provides restart support through the PDC soft-reset register, and reports reset cause.

## Important APIs/data structures
- `struct pdc_wdt_dev` contains the embedded `watchdog_device`, `sys` and `wdt` clocks, and MMIO base.
- `pdc_wdt_ops` implements start, stop, ping, set_timeout, and restart.
- Registers include `PDC_WDT_CONFIG`, `PDC_WDT_TICKLE1/2`, and `PDC_WDT_SOFT_RESET`.
- Module parameters: `heartbeat` and `nowayout`.

## Control flow
Probe allocates managed state, maps MMIO, enables `sys` and `wdt` clocks, validates the watchdog clock rate, computes min/max timeout from the 5-bit delay field, initializes the watchdog, stops it, reads the tickle status to populate `bootstatus`, then registers with devm watchdog helpers. Set-timeout stores the requested seconds and writes `order_base_2(timeout * clk_rate) - 1`; start applies the timeout and sets the enable bit. Stop clears enable and tickles once to complete the stop. Ping writes two magic tickle values. Restart asserts `PDC_WDT_SOFT_RESET`.

## Dependencies
Depends on platform MMIO resources, device tree compatible `img,pdc-wdt`, clock framework names `sys` and `wdt`, `linux/log2.h` for timeout rounding, and watchdog core managed registration.

## Integration points
Registered as platform driver `imgpdc-wdt` with OF matching. The watchdog participates in reboot and unregister shutdown through `watchdog_stop_on_reboot()` and `watchdog_stop_on_unregister()`, and restart priority is set to 128.

## Risks
Timeouts are rounded up to powers of two in watchdog-clock cycles, so actual reset times can be much longer than requested. Clock-rate validation is critical because delay field overflow would misprogram hardware. Stop requires a final tickle. Reset-cause reporting depends on status encoded in `TICKLE1`.

## Test/build signals
Build signal is successful platform-driver compilation with clock and watchdog APIs. Runtime probe should log reset cause and register `/dev/watchdog*`. Hardware tests should verify actual timeout rounding, start/stop/ping behavior, and restart assertion.
