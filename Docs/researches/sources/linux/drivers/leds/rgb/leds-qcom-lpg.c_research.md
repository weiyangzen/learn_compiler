# Research: sources/linux/drivers/leds/rgb/leds-qcom-lpg.c

## Purpose
This driver exposes Qualcomm PMIC LPG/PWM blocks as Linux LED class devices, multicolor LED class devices, and a PWM chip. It supports direct PWM brightness, blinking, hardware pattern playback through LPG LUT RAM, and newer PPG-style pattern playback through SDAM/NVMEM plus PBS triggers.

## Important APIs/Data Structures
The central state is `struct lpg`, which holds the parent regmap, mutex, match-data, optional PWM chip, LUT allocation bitmap, optional SDAM/NVMEM devices, optional PBS client, TRILED configuration, and `struct lpg_channel` array. `struct lpg_channel` tracks each hardware channel's register base, subtype, TRILED bit, LUT bit, SDAM offset, PWM parameters, brightness state, and pattern state. `struct lpg_led` groups one or more channels behind a single LED class object and embeds either `struct led_classdev` or `struct led_classdev_mc`.

Public subsystem hooks are `brightness_set_blocking`, `blink_set`, `pattern_set`, `pattern_clear`, and `struct pwm_ops` (`request`, `apply`, `get_state`). Device-specific tables are `struct lpg_data` and `struct lpg_channel_data`, selected through the OF match table for PM660L, PM8150, PM8350C, PM8916, PM8941, PM8994, PMI632, PMI8950, PMI8994, PMI8998, PMC8180C, and PMK8550 compatibles.

## Control Flow
`lpg_probe()` allocates state, gets match data and the parent regmap, initializes channels from static data, parses optional `qcom,dtest`, configures optional TRILED, attaches optional SDAM/PBS resources, allocates the LUT bitmap, registers LED children from device tree, applies DTEST wiring, then registers a PWM chip.

LED brightness calls flow through `lpg_brightness_single_set()` or `lpg_brightness_mc_set()` into `lpg_brightness_set()`. That computes frequency/duty or enables an existing pattern, writes channel registers via `lpg_apply()`, toggles TRILED enable bits, and starts LUT/PBS triggers when needed. Blink calls use `lpg_blink_set()`, while hardware pattern calls validate the LED trigger pattern format, allocate LUT space, store brightness entries in LPG registers or SDAM, and then enable playback by setting brightness to full.

PWM users enter through `lpg_pwm_apply()`, which rejects inverted polarity, calculates the closest supported period/duty, updates `chan->enabled`, and applies the same hardware programming path used by LEDs. `lpg_pwm_get_state()` reconstructs current PWM state from hardware registers.

## Dependencies
The file depends on platform-device probing, OF match data and child nodes, regmap access from the parent PMIC, LED class and multicolor LED class APIs, PWM framework APIs, optional NVMEM consumers, optional Qualcomm PBS client support, bitmap allocation, and device-tree LED properties such as `reg`, `color`, `default-state`, `linux,default-trigger`, `qcom,power-source`, `qcom,dtest`, and `nvmem-names`.

## Integration Points
It integrates with LED sysfs, multicolor LEDs, hardware LED pattern support, PWM consumers, Qualcomm SPMI PMIC regmaps, TRILED blocks, SDAM NVMEM providers, and PBS trigger hardware. Device tree bindings must describe both the PMIC-compatible parent node and child LED channel mapping; channels marked in use by LEDs are refused to PWM consumers via `lpg_pwm_request()`.

## Risks
The PWM frequency search deliberately chooses an equal-or-shorter supported period and can reject very short periods. PWM updates are documented as non-atomic, so duty/period changes can transiently mix old and new settings. LUT allocation is global to the device and pattern cleanup must release the same range. SDAM devices have more constrained pattern semantics: no ping-pong playback and limited pause support without a dedicated LUT SDAM. Hardware pattern format validation is strict and rejects linear-transition patterns. Register programming errors from most `regmap_write()` calls are not propagated because the apply path is `void`, so probe-time and subsystem-level failures are easier to catch than runtime write failures.

## Test/Build Signals
Build coverage comes from enabling the Qualcomm LPG LED driver and its dependencies for an OF/regmap platform. Probe success requires a parent regmap and valid match data. Functional signals include LED class registration, multicolor LED registration for RGB/MULTI nodes, successful PWM chip registration, visible LED sysfs brightness/blink/pattern controls, valid `pwm_apply_state()` behavior, and pattern playback on LUT or SDAM/PBS hardware.
