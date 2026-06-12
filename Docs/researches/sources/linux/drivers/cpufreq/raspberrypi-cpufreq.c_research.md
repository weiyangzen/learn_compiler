# Research: sources/linux/drivers/cpufreq/raspberrypi-cpufreq.c

## Purpose
- Creates a runtime OPP table for Raspberry Pi CPUs by querying the firmware-backed CPU clock for its minimum and maximum supported rates.
- Delegates actual cpufreq policy behavior to a spawned `cpufreq-dt` platform device.

## Important APIs/Data Structures
- Global `cpufreq_dt` platform-device handle.
- `RASPBERRYPI_FREQ_INTERVAL`: 100 MHz stepping used to synthesize OPP entries.
- `raspberrypi_cpufreq_probe()` and `raspberrypi_cpufreq_remove()`.

## Control Flow
- Probe gets CPU0's device and clock, asks firmware/clock code for the rounded minimum and maximum rates, then creates one dynamic OPP every 100 MHz in that range.
- After OPP creation, it registers a simple `"cpufreq-dt"` platform device so the generic DT driver can manage policies.
- On failure or remove, it removes all dynamic OPPs and unregisters the helper platform device.

## Dependencies
- Raspberry Pi clock driver behavior for `clk_round_rate()`.
- OPP framework for dynamic table creation.
- The generic `cpufreq-dt` driver for actual cpufreq policy registration.

## Integration Points
- Registers as `"raspberrypi-cpufreq"` but does not itself register a cpufreq driver.
- Uses CPU0 as the source of truth for firmware-configured min/max frequency limits.

## Risks
- The 100 MHz interval is an assumption about the available operating points; firmware exposing odd intermediate steps would be rounded away.
- Voltage is set to `0` in all dynamic OPPs, so any voltage behavior must come from lower layers rather than this file.

## Test/Build Signals
- The comments explicitly note probe deferral against `clk-raspberrypi`.
- Probe logs clear failures for missing CPU devices, clocks, or child platform-device registration.
