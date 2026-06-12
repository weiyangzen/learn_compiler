# Research: sources/linux/drivers/leds/trigger/Kconfig

## Purpose
This Kconfig file defines optional LED trigger support and each in-tree trigger that can drive LED class devices from timers, subsystem events, panic state, input activity, network activity, and other kernel signals.

## Important APIs/Data Structures
The top-level symbol is `LEDS_TRIGGERS`, a bool gated by `LEDS_CLASS`. Child symbols include `LEDS_TRIGGER_TIMER`, `ONESHOT`, `DISK`, `MTD`, `HEARTBEAT`, `BACKLIGHT`, `CPU`, `ACTIVITY`, `GPIO`, `DEFAULT_ON`, `TRANSIENT`, `CAMERA`, `PANIC`, `NETDEV`, `PATTERN`, `TTY`, and `INPUT_EVENTS`.

## Control Flow
When `LEDS_TRIGGERS` is disabled, all child trigger options are hidden and disabled. When enabled, individual triggers can be built in or as modules depending on their type and dependency constraints.

## Dependencies
Trigger-level dependencies include `ATA` for disk, `MTD` for MTD, `!PREEMPT_RT` for CPU, `GPIOLIB || COMPILE_TEST` for GPIO, `NET` for netdev, `TTY` for tty, and `INPUT` for input-events. Several options are bool because they are expected to be built into core subsystem paths.

## Integration Points
This file feeds the trigger Makefile and exposes trigger choices to LED class users through sysfs trigger names. It also notes that the iptables LED trigger is configured elsewhere under Netfilter.

## Risks
Trigger symbols can silently disappear when a dependency is absent, which can change LED behavior for board defaults using `linux,default-trigger`. Built-in-only triggers cannot be loaded later as modules.

## Test/Build Signals
Build signals are generated `CONFIG_LEDS_TRIGGER_*` symbols and matching objects in `drivers/leds/trigger/Makefile`. Runtime signal is the presence of selected trigger names in each LED's `trigger` sysfs attribute.
