# Research: sources/linux/drivers/watchdog/pm8916_wdt.c

## Purpose
This file implements a watchdog-core driver for the Qualcomm PM8916 PON PMIC watchdog. It programs two-stage S1/S2 timers through a parent regmap, supports optional bark/pretimeout IRQs, reports PMIC reset reasons, and configures hard reset on bite.

## Important APIs/data structures
`struct pm8916_wdt` stores the parent regmap, embedded watchdog, and PON base address. Register constants cover POFF reasons, bark status, S1/S2 timers, reset type, enable, and pet registers. `pm8916_wdt_ops` provides start, stop, ping, set-timeout, and set-pretimeout.

## Control flow
Probe obtains the grandparent PMIC regmap and parent PON base address, optionally requests a bark IRQ, reads POFF reason registers into bootstatus flags, checks whether S2 reset is already enabled to set `WDOG_HW_RUNNING`, writes hard-reset mode, initializes watchdog limits/defaults, sets drvdata, configures timers, and registers the watchdog. Start sets S2 reset enable. Stop clears it. Ping writes the pet bit. Timeout and pretimeout setters update the watchdog fields and write S1/S2 timer values. The ISR reads realtime interrupt status and notifies pretimeout if bark is active. PM stop/start mirrors active watchdog state.

## Dependencies
The driver depends on platform devices created below a PM8916 PON/MFD hierarchy, regmap, device properties, optional IRQ, OF matching, and watchdog core.

## Integration points
It binds `qcom,pm8916-wdt`. Bootstatus maps PMIC watchdog, undervoltage, and overheat POFF reasons to watchdog flags. Pretimeout support is enabled only when an IRQ is available.

## Risks
Timer configuration writes `timeout - pretimeout` without local validation, relying on watchdog core constraints to prevent underflow. Regmap and base address are pulled from parent relationships, so device hierarchy must match the comment. Suspend stops an active watchdog, which may matter for nowayout policy depending on system expectations.

## Test/build signals
Build requires regmap, OF/property APIs, platform bus, IRQ support, and watchdog core. Runtime tests should verify parent regmap lookup, POFF bootstatus mapping, hard-reset mode write, S1/S2 timer programming, bark IRQ notification, `WDOG_HW_RUNNING` detection, and suspend/resume behavior.
