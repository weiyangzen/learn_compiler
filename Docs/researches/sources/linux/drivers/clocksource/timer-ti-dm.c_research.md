# Research: sources/linux/drivers/clocksource/timer-ti-dm.c

## Purpose
This is the main OMAP/TI dual-mode timer driver. It exposes a reusable timer API to other kernel drivers, manages timer reservation and runtime power, and probes timer instances as platform devices.

## Important APIs/Data Structures
- `struct dmtimer` is the central object: it holds the exported `struct omap_dm_timer` cookie, IRQ/register layout, PM state, capability flags, errata flags, saved context, and list membership.
- `dmtimer_read()` / `dmtimer_write()` abstract posted versus non-posted register access.
- `_omap_dm_timer_request()` implements timer reservation by any/id/capability/node.
- The exported operations table `dmtimer_ops` covers request/free, source selection, IRQ control, start/stop, load/match/PWM, prescaler, counter/status IO, and capture support.
- Probe/remove are `omap_dm_timer_probe()` and `omap_dm_timer_remove()`.

## Control Flow
- Probe gets platform data or OF match data, maps registers, derives capabilities from DT, configures clock/notifier state, optionally registers CPU PM context callbacks, initializes runtime PM, clears timer state for non-reserved timers, and links the timer into `omap_timer_list`.
- Timer consumers request a timer through the ops table, which marks it reserved under `dm_timer_lock`, powers it up with `omap_dm_timer_prepare()`, applies reset if required, and enables posted mode unless errata forbid it.
- Runtime APIs resume the device, perform register operations, and often `pm_runtime_put_sync()` on exit.
- Remove unregisters CPU PM notifications, drops the timer from the global list, and disables runtime PM.

## Dependencies
- Platform driver core, OF match data, runtime PM, CPU PM, clock framework, `clocksource/timer-ti-dm.h`, and TI platform data.
- Shares the hardware family with `timer-ti-dm-systimer.c`, but serves general-purpose consumers instead of early system-timer selection.

## Integration Points
- Exported as a platform driver named `omap_timer`.
- Supplies `struct omap_dm_timer_ops` to platform data consumers.
- Uses DT properties such as `ti,timer-alwon`, `ti,timer-dsp`, `ti,timer-pwm`, and `ti,timer-secure`.
- Registers fclk notifiers to track clock-rate changes for stop delays and timing-sensitive behavior.

## Risks
- Reservation logic is global and stateful; misuse by consumers can strand timers as reserved.
- Posted-mode handling is conditional on errata, so drivers that assume cheap register writes may behave differently across SoCs.
- Non-always-on timers save/restore context through CPU PM notifiers, which increases sensitivity to incomplete state capture.

## Test/Build Signals
- Built as a normal platform driver with `module_platform_driver(omap_dm_timer_driver)`.
- OF match table differentiates errata-bearing OMAP3+/AM335x/DM816 timers from AM6 timers.
- Probe, runtime PM, and reset paths emit errors, giving practical bring-up signals for platform validation.
