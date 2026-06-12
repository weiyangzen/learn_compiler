# Research: sources/linux/arch/arm/mach-pxa/sharpsl_pm.c

## Purpose
Implements the shared Sharp Zaurus battery charging and power-management driver used by Spitz-family PXA boards. It owns battery polling, charger state changes, offline charging, APM status export, and suspend entry coordination.

## Important APIs/Data Structures
- `struct sharpsl_pm_status sharpsl_pm` is the global runtime state, carrying timers, flags, charge mode, battery statistics, and the board hook table from `sharpsl_pm.h`.
- `sharpsl_pm_pxa_read_max1111()`, `sharpsl_battery_kick()`, and `sharpsl_pm_led()` are the reusable entry points exported to board code.
- `sharpsl_pm_probe()` and `sharpsl_pm_remove()` bind the `sharpsl-pm` platform device, register sysfs battery attributes, request GPIO IRQs, and install suspend ops.
- The charger flow is split across `sharpsl_charge_on()`, `sharpsl_charge_off()`, `sharpsl_charge_error()`, `sharpsl_charge_toggle()`, and the AC/full/fatal IRQ handlers.

## Control Flow
Probe initializes timers, LED trigger support, GPIO/IRQ wiring, and delayed work. The delayed work function `sharpsl_battery_thread()` repeatedly samples board-supplied voltage/temperature/AC signals, updates thresholds and APM state, and requeues itself. AC-present and charge-full interrupts do not do heavy work directly; they arm timers that debounce the event and then transition charge state. Suspend enters through `corgi_pxa_pm_enter()`, which may run offline charging loops before delegating to the PXA PM core and board pre/post-suspend hooks.

## Dependencies
Depends on generic kernel timer, workqueue, GPIO, LED, platform-device, suspend, and APM-emulation infrastructure plus PXA PM/register headers (`pm.h`, `pxa2xx-regs.h`, `regs-rtc.h`). Hardware sampling and charge control are delegated through the `struct sharpsl_charger_machinfo` callbacks.

## Integration Points
Board files such as `spitz_pm.c` provide the `machinfo` callbacks and create the `sharpsl-pm` platform device. The file also integrates with system suspend via `suspend_set_ops()`, with userspace via sysfs battery attributes and APM status, and with LED triggers for charger/error indication.

## Risks
The driver is heavily timing- and threshold-driven, with many `mdelay()` waits and ADC averaging heuristics. Wrong board hook implementations or stale calibration tables can cause false fatal-battery decisions or incorrect offline charging behavior. The code also mixes generic PM flow with Sharp-specific wake logic, so suspend regressions are easy to introduce.

## Test/Build Signals
Built as a platform driver and registered by `module_init(sharpsl_pm_init)`. Useful signals are successful platform probe, sysfs battery attributes, working charger LED events, and suspend/resume paths that re-enter through the installed Sharp suspend ops.
