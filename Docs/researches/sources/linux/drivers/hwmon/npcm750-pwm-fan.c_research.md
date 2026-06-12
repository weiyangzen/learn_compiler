# Research: sources/linux/drivers/hwmon/npcm750-pwm-fan.c

## Purpose
This platform driver supports Nuvoton NPCM7xx/NPCM8xx PWM outputs and fan tachometer inputs. It exposes PWM duty controls, fan RPM readings, and optional thermal cooling devices for device-tree described PWM/fan pairs.

## Important APIs/data structures
- `struct npcm7xx_pwm_fan_data` holds PWM and fan MMIO bases, clocks, IRQs, presence masks, tachometer state, a polling timer, cooling devices, SoC match data, and fan selection state.
- `struct npcm7xx_fan_dev` stores per-fan capture state, pulses per revolution, and captured counter values.
- `struct npcm7xx_cooling_device` bridges one PWM channel to the thermal cooling framework using device-tree `cooling-levels`.
- `npcm7xx_pwm_config_set()` programs PWM comparator and enable/invert bits for one channel.
- `npcm7xx_fan_polling()` and the fan interrupt path coordinate capture windows for tachometer count updates.
- `npcm7xx_chip_info` exposes 12 PWM channels and 16 fan channels through hwmon, with visibility gated by device-tree configuration and SoC maximum PWM count.

## Control flow
Probe maps named `pwm` and `fan` resources, obtains clocks, initializes PWM frequency and fan capture registers, requests one IRQ per fan module, parses each child node to enable a PWM output and associated tach channels, registers hwmon, and starts the polling timer if any tach input is present. The timer starts capture for a rotating subset of fan modules, IRQ handling records captures or timeout-like states, and hwmon reads convert stored counts into RPM.

## Dependencies
The driver depends on platform devices with named MMIO resources, clock providers named `pwm` and `fan`, per-module IRQs, Open Firmware child nodes with `reg` and `fan-tach-ch`, optional `cooling-levels`, hwmon, thermal cooling device helpers, timers, and spinlocks.

## Integration points
Device-tree compatible strings select NPCM7xx with 8 PWM channels or NPCM8xx with 12 PWM channels. HWMON exposes PWM and fan attributes, while optional thermal registration lets thermal zones set PWM states through `thermal_cooling_device_ops`. The driver also integrates with interrupt handling for hardware capture completion.

## Risks
The tachometer path is split between timer-driven capture setup and IRQ updates, so races around `fan_st_flg`, `fan_cnt`, and module locks can affect RPM freshness. Device-tree validation is important because missing or invalid `fan-tach-ch` values abort child setup. PWM writes directly change enable/invert bits, so zero duty intentionally disables and inverts output; future changes must preserve that hardware convention.

## Test/build signals
Build coverage needs platform, OF, hwmon, thermal, clock, interrupt, and MMIO helpers. Runtime signals include successful resource/clock/IRQ acquisition, hwmon visibility only for configured channels, PWM duty writes reflected in comparator registers, RPM changing with fan speed, timer activity only when fan channels exist, and cooling state changes programming the expected duty levels.
