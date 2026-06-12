# Research: sources/linux/drivers/input/keyboard/snvs_pwrkey.c

## Purpose

This file implements the i.MX SNVS ON/OFF power-key driver. It reads SNVS system-controller registers, handles SoC revision-specific press/release behavior, and reports the configured power key through the input subsystem.

## Important APIs/Data Structures

- `struct pwrkey_drv_data` stores the SNVS regmap, IRQ, keycode, current state, wakeup flag, polling timer, input device, and SNVS minor revision.
- `imx_snvs_pwrkey_interrupt()` handles SPO interrupts and clears status.
- `imx_imx_snvs_check_for_events()` polls the high-power status button bit after debounce and during long presses.
- `imx_snvs_pwrkey_probe()` wires DT properties to regmap, clock, timer, IRQ, input, and wake IRQ setup.

## Control Flow

Probe requires an OF node, obtains the SNVS syscon regmap from `regmap`, reads optional `linux,keycode`, enables an optional clock, reads wakeup and optional `power-off-time-sec`, programs long-press power-off timing, records SNVS revision, enables debounce power-key detection, clears pending SPO, sets up the timer and input device, requests the IRQ, registers input, and configures wake IRQ. On interrupt, the driver wakes the system, checks low-power status, either synthesizes press/release for first-generation i.MX6 or schedules debounce polling, clears SPO, and returns. The timer reports state changes and reschedules while pressed.

## Dependencies

The driver depends on OF, syscon regmap, optional clocks, platform IRQs, timer/jiffies, input core, and PM wake IRQ helpers.

## Integration Points

It binds to `fsl,sec-v4.0-pwrkey`, uses a parent SNVS regmap phandle, defaults to `KEY_POWER`, and supports `wakeup-source` and `power-off-time-sec`.

## Risks

Revision-specific behavior is important: older hardware only interrupts on release. Regmap read/write errors in interrupt/timer paths are mostly not propagated. Incorrect power-off timing values abort probe.

## Test/Build Signals

Signals include successful syscon lookup, LPCR programming, input registration, SPO interrupt delivery, timer-based press/release reporting on newer revisions, synthetic events on minor revision zero, and wake-from-suspend through `dev_pm_set_wake_irq()`.
