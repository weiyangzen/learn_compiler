# Research: sources/linux/drivers/sbus/char/bbc_envctrl.c

## Purpose
Implements UltraSPARC-III BBC environmental control using BBC I2C temperature sensors and fan controllers, including thermal monitoring, fan-speed policy, and orderly shutdown on unsafe temperatures.

## Important APIs/Data Structures
`struct temp_limits` defines warning, shutdown, and hardware poweroff thresholds. Global lists `all_temps` and `all_fans` track `struct bbc_cpu_temperature` and `struct bbc_fan_control` from `bbc_i2c.h`. Public entry points are `bbc_envctrl_init` and `bbc_envctrl_cleanup`. Important helpers include `set_fan_speeds`, `get_current_temps`, `analyze_ambient_temp`, `analyze_cpu_temp`, `maybe_new_fan_speeds`, `fans_full_blast`, and the `kenvctrld` thread.

## Control Flow
Initialization walks BBC I2C child devices, attaches `temperature` nodes as MAX1617 sensors and `fan-control` nodes as fan DACs, programs sensor conversion and hard poweroff limits, initializes fan speeds, and starts `kenvctrld` if both sensors and fans exist. The thread sleeps for five seconds, samples temperatures, updates moving averages, computes per-sensor fan actions, applies the highest-priority action across all sensors, and calls `orderly_poweroff(true)` if shutdown thresholds are crossed. Cleanup stops the thread and detaches all clients.

## Dependencies
Depends on the local BBC I2C client API, `max1617.h` register constants, platform device node names, kernel threads, delays, reboot/poweroff support, and Open Firmware platform data.

## Integration Points
`bbc_i2c.c` calls `bbc_envctrl_init` during BBC I2C probe and `bbc_envctrl_cleanup` during remove. The driver shares bus-local and global lists from `struct bbc_i2c_bus` so each BBC controller owns its attached sensors and fans while policy can consider all devices.

## Risks
The file explicitly warns that misprogramming sensors can cut power immediately. Threshold defaults are hardcoded and only cover two sensors. Fan policy assumes specific fan register offsets and speed ranges. Cleanup stops monitoring and sets all fans full blast; incorrect detach order could leave clients claimed or fans at stale speeds.

## Test/Build Signals
Build as part of the composite `bbc` object. Runtime signals include discovery of temperature and fan-control children, successful MAX1617 register writes, periodic temperature sampling, fan speed changes within `FAN_SPEED_MIN` and `FAN_SPEED_MAX`, warning logs near thresholds, and orderly shutdown behavior under simulated overtemperature.
