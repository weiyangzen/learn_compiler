# Research: sources/linux/drivers/input/misc/nxp-bbnsm-pwrkey.c

## Purpose
This file implements the NXP i.MX93 BBNSM power-key input driver. It reports BBNSM button-off events as a Linux power key, uses a timer to debounce and detect release, and configures the BBNSM block as a wake source.

## Important APIs/Data Structures
`struct bbnsm_pwrkey` stores the syscon regmap, IRQ, keycode, current key state, suspend flag, debounce/repeat timer, and input device. The driver uses BBNSM registers `BBNSM_CTRL`, `BBNSM_EVENTS`, and bit fields such as `BBNSM_BTN_PRESSED`, `BBNSM_BTN_OFF`, and `BBNSM_DP_EN`.

## Control Flow
`bbnsm_pwrkey_probe()` allocates state, gets the parent syscon regmap, reads optional `linux,code` with `KEY_POWER` default, gets the platform IRQ, enables DP mode, clears stale power-key events, initializes the timer, allocates/registers input, requests a shared IRQ, enables wakeup, and attaches the IRQ as a wake IRQ. `bbnsm_pwrkey_interrupt()` filters for `BBNSM_BTN_OFF`, issues a wakeup event, synthesizes a press if the system was suspended, arms the debounce timer, clears the event bit, and returns handled.

`bbnsm_pwrkey_check_for_events()` reads current button state, reports only changes, relaxes the wakeup source after a state change, and re-arms itself while the button remains pressed. Suspend marks the device as suspended; resume clears the flag. Remove clears wake IRQ and wakeup state.

## Dependencies
The file depends on syscon/regmap, platform IRQs, input core, timers, jiffies, wakeup/PM wakeirq helpers, and OF matching. It matches `nxp,imx93-bbnsm-pwrkey`.

## Integration Points
The BBNSM node must be below a syscon parent so `syscon_node_to_regmap(np->parent)` succeeds. User space sees a BUS_HOST input device named after the platform device, normally reporting `KEY_POWER`. The driver participates in system wakeup through `device_init_wakeup()` and `dev_pm_set_wake_irq()`.

## Risks
Regmap reads and writes in IRQ/timer paths do not always check errors, so transient register failures can suppress or misreport state. The suspended path forces a press once per suspend/resume cycle to avoid missed wake presses, which can create a press before timer-confirmed state. Timer teardown relies on the devm action.

## Test/Build Signals
Build hooks are `MODULE_DEVICE_TABLE(of, bbnsm_pwrkey_ids)` and `module_platform_driver(bbnsm_pwrkey_driver)`. Testing should cover stale-event clearing, press/release debounce, long press timer repeat, wake from suspend, custom keycode, shared IRQ filtering, and remove while timer is active.
