# Research: sources/linux/drivers/rtc/rtc-m41t80.c

## Purpose
This file implements an I2C RTC driver for the ST M41T80 family and compatible RV4162 devices. It supports RTC time, alarm IRQs, optional battery status in proc output, optional square-wave clock output, and optional watchdog miscdevice support.

## Important APIs and Data Structures
`struct m41t80_data` stores feature bits, I2C client, RTC device, and common-clock state when enabled. Feature flags describe halt, battery-low, square-wave, watchdog, and alternate square-wave register layouts. `m41t80_rtc_ops` exposes time, alarm, and proc hooks. Optional sections define `clk_ops` for square-wave output and file operations for `/dev/watchdog`.

## Control Flow
Probe validates SMBus block and byte support, allocates state, reads match data, allocates the RTC device, requests a threaded IRQ when present, configures wakeup/alarm feature bits, clears HT and ST bits, optionally registers the watchdog and square-wave clock, then registers the RTC. Time reads reject oscillator-failure status, bulk-read BCD fields, and assume 20xx. Time writes update BCD registers and, when OF is set, restart the oscillator and clear OF after a 4 second stabilization delay. Alarm operations program the alarm month/day/hour/min/sec block, clear AF, and toggle AFE. IRQ handling clears AF and disables AFE before reporting the alarm event.

## Dependencies
The driver depends on I2C SMBus transfers, RTC core, OF and I2C IDs, optional common clock framework, optional watchdog APIs, reboot notifier support, and kernel mutexes.

## Integration Points
It binds many `st,m41t*` and `microcrystal,rv4162` compatibles. `wakeup-source` enables wake behavior even without normal IRQ setup. Optional `clock-output-names` changes the square-wave provider name, while a child node named `clock` suppresses dynamic clock registration.

## Risks
The watchdog implementation uses global `save_client` and miscdevice state, so only one effective watchdog instance is expected. Oscillator-failure recovery sleeps for 4 seconds during `set_time`. The driver assumes 2000-2099 and ignores the century bit. Optional IRQ absence clears alarm/update interrupt features, so alarm tests must distinguish polling from IRQ operation.

## Test and Build Signals
Build variants should include base RTC, `CONFIG_COMMON_CLK`, and `CONFIG_RTC_DRV_M41T80_WDT`. Runtime signals include OF/BL status behavior, HT/ST clearing during probe, alarm IRQ clear/disable behavior, square-wave clock registration and rate changes, and watchdog open/ioctl/disable paths.
