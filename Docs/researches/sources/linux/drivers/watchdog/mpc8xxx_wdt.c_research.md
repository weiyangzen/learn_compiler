# Research: sources/linux/drivers/watchdog/mpc8xxx_wdt.c

## Purpose
Watchdog driver for Freescale/NXP MPC8xx, MPC83xx, MPC86xx, and related PowerPC watchdog blocks. It programs SWCRR/SWSRR registers, supports reset-vs-interrupt mode, and handles non-stoppable hardware.

## Important APIs/data structures
- `struct mpc8xxx_wdt` maps the hardware watchdog registers.
- `struct mpc8xxx_wdt_type` describes SoC-specific prescaler/freeze behavior.
- `struct mpc8xxx_wdt_ddata` stores watchdog_device, base, clock frequency, and type data.
- `mpc8xxx_wdt_ops` implements start and ping; stop is intentionally absent for enabled hardware.

## Control flow
Init registers the platform driver. Probe maps MMIO, obtains clock frequency, selects OF match type, computes timeout register value from module/default timeout, initializes watchdog metadata and nowayout, detects already-running hardware, and registers. Start writes SWCRR with timeout count, enable, reset/interrupt selection, prescale, and optional freeze bits, then pings with the two-word service sequence. Ping writes the service sequence to SWSRR. Timeout is configured at probe/start time from module parameter.

## Dependencies
Depends on OF platform matching, PowerPC watchdog register semantics, clock/frequency data from device tree, watchdog core, and endian-aware MMIO accessors.

## Integration points
Matches several `fsl,*-wdt` compatible strings. It exposes watchdog core ABI and uses module parameters `timeout`, `reset`, and `nowayout` to influence hardware behavior.

## Risks
Many MPC watchdogs cannot be stopped after enable, so the driver only offers start/ping. Timeout field is 16-bit upper half of SWCRR and depends on bus clock/prescaler. The `reset` module parameter can select interrupt instead of reset behavior. Already-running watchdogs must be marked as hardware running so the core keeps pinging.

## Test/build signals
Build with OF and PowerPC/watchdog support. Runtime tests should confirm clock-derived timeout programming, service sequence writes, already-running detection, reset-vs-interrupt mode, and reset after missed keepalive.
