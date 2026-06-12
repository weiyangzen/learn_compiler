# Research: sources/linux/drivers/platform/arm64/lenovo-thinkpad-t14s.c

## Purpose
This file implements an I2C EC driver for the Qualcomm-based Lenovo ThinkPad T14s. It exposes EC-controlled platform LEDs, keyboard backlight, audio mute LEDs, and extra key events, and it sends EC modern-standby notifications on system sleep.

## Important APIs/Data Structures
`struct t14s_ec` stores the regmap, LED class devices, keyboard backlight, audio LEDs, and input device. `struct t14s_ec_led_classdev` wraps a LED class device with EC LED id and cached state. The driver defines a custom `regmap_bus` using `t14s_ec_read()` and `t14s_ec_write()`, plus sparse-keymap entries through `t14s_keymap`.

## Control Flow
Probe creates the EC state, initializes a regmap over custom I2C command framing, registers four platform LEDs, registers keyboard backlight and audio mute LEDs, creates an input device with sparse-keymap mappings, and requests a threaded IRQ. The IRQ handler reads one EC event and either updates keyboard backlight hardware state, reports mapped key events, logs status-only events, or reports unknown events. Suspend sends the standby-entry value three times and suspends the keyboard backlight LED; resume sends standby-exit three times and resumes the LED.

## Dependencies
The file depends on I2C, regmap, input, sparse-keymap, LEDs, bitfield helpers, and PM. Its Kconfig selects LED and sparse-keymap support and optionally integrates with sound control LED triggers.

## Integration Points
The OF compatible is `lenovo,thinkpad-t14s-ec`; the I2C id is `thinkpad-t14s-ec`. User-visible integrations are Linux LED class devices, input events for Fn key combinations, and audio mute LED triggers.

## Risks
The custom I2C read path uses two raw `__i2c_transfer()` calls under `i2c_lock_bus()` and inserts fixed sleeps, so timing assumptions are hardware-specific. Wakeup is disabled because event masking is not implemented, which avoids unwanted wakeups but means EC events cannot currently wake the system. Many event ids are logged only, so related features may need future subsystem integration.

## Test/Build Signals
Build is controlled by `CONFIG_EC_LENOVO_THINKPAD_T14S`. Runtime tests should verify LED registration and brightness/blink behavior, keyboard backlight hardware-change notification on Fn+Space, sparse-keymap events, and suspend/resume EC writes.
