# Research: sources/linux/drivers/cpufreq/highbank-cpufreq.c

## Purpose
This file is not a full cpufreq driver by itself; it is a Highbank/ECX-2000 platform shim that registers a clock-rate notifier so the platform management engine can raise or lower voltage around frequency changes performed by the generic `cpufreq-dt` driver.

## Important APIs/Data Structures
- `hb_voltage_change()` packages an IPC message containing the target MHz and sends it to the EnergyCore Management Engine through `pl320_ipc_transmit()`.
- `hb_cpufreq_clk_nb` is a `struct notifier_block` registered on the CPU clock.
- The only init path is `hb_cpufreq_driver_init()`, which conditionally instantiates a `cpufreq-dt` platform device after setting up the notifier.

## Control Flow
- Module init first checks the machine compatibility string and exits early on non-Highbank systems.
- It fetches CPU0's device and OF node, gets the CPU clock, and registers `hb_cpufreq_clk_notify()` as a clock-rate notifier.
- During PRE_RATE_CHANGE, if frequency is increasing, the notifier retries `hb_voltage_change()` up to `HB_CPUFREQ_VOLT_RETRIES` before allowing the rate change.
- During POST_RATE_CHANGE, if frequency decreased, it similarly notifies the management engine to lower voltage afterward.
- Once the notifier is in place, the file creates a `cpufreq-dt` platform device so the generic DT cpufreq driver handles the actual frequency transitions.

## Dependencies
- Depends on OF machine matching, the common clock notifier API, the PL320 IPC interface, CPU device lookup, and the generic `cpufreq-dt` platform driver existing elsewhere.
- No local cpufreq driver callbacks are implemented here; all cpufreq mechanics come from `cpufreq-dt`.

## Integration Points
- This file's main integration point is the CPU clock. The registered notifier wraps frequency changes initiated by `cpufreq-dt`.
- It also acts as a platform-device instantiator for `cpufreq-dt`, effectively composing platform-specific voltage sequencing with a generic cpufreq backend.

## Risks
- The file never unregisters the clock notifier or the instantiated platform device; it is clearly intended as a built-in one-shot platform setup path, not a hot-unloadable module.
- Voltage changes rely on IPC retries and return `NOTIFY_BAD` on repeated failure, which blocks clock changes but does not provide richer recovery.
- It assumes the CPU clock and OF node are available on CPU0 and that the ECME firmware understands the fixed IPC payload format.

## Test/Build Signals
- Build success requires the Highbank platform dependencies and `cpufreq-dt`.
- Runtime signals include Highbank-only activation, successful clock notifier registration, and creation of a `cpufreq-dt` device.
- Good regressions include upward and downward rate changes with injected IPC failures to confirm PRE/POST ordering and retry limits.
