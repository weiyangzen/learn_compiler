# Research: sources/linux/drivers/hwmon/ftsteutates.c

## Purpose

`ftsteutates.c` is an I2C hwmon and watchdog driver for the Fujitsu Technology Solutions Teutates system-monitoring controller. It exposes up to 16 temperatures, 8 fans, 8 fan-to-temperature source mappings, 4 voltages, and an integrated watchdog through modern hwmon channel-info callbacks.

## Important APIs/data structures

- `normal_i2c` scans address `0x73`; `fts_id` contains `ftsteutates`.
- `struct fts_data` stores the I2C client, update timestamp, watchdog device, watchdog resolution, cache-valid flag, voltage array, temperature inputs/alarm bits, fan presence/input/source/alarm arrays.
- Register helpers `fts_read_byte()` and `fts_write_byte()` select a page through `FTS_PAGE_SELECT_REG` before accessing the low byte of a 16-bit logical register.
- `fts_update_device()` is the central cache refresher for device readiness, fan presence/events/inputs/sources, sensor events, all temperatures, and all voltages.
- Watchdog functions (`fts_wd_set_resolution`, `fts_wd_set_timeout`, `fts_wd_start`, `fts_wd_stop`, `fts_watchdog_init`) use the kernel watchdog framework.
- `fts_ops` implements modern hwmon `.is_visible`, `.read`, and `.write` callbacks, with `fts_info` describing chip, temp, fan, pwm, and voltage channels.

## Control flow

The I2C detect path verifies a minimum revision, three fixed detect-register values, and device ID `0x11`, then sets the board type. `fts_probe()` further requires address `0x73` and a Baseboard Management Controller device ID with Teutates sub-ID, allocates `struct fts_data`, reads the revision, registers a devm hwmon device with `fts_chip_info`, initializes the watchdog, and logs the detected revision.

Each hwmon read first calls `fts_update_device()`. The updater uses a two-second cache; when stale, it checks the device-status ready bit, reads fan presence and event bits, reads fan input/source for present fans while marking absent sources invalid, reads temperature alarm bits and all temperature values, then reads all voltage values.

Reads convert raw values to hwmon units: temperatures are `(raw - 64) * 1000`, fan RPS values become RPM by multiplying by 60, voltages scale to millivolts with a 3.3 V reference, and PWM auto-channel output returns a bitmask for the fan's controlling temperature source. Writes only clear temperature or fan alarms; nonzero writes are rejected, and clear operations set bit 0 in the relevant control register and invalidate the cache.

Watchdog init reads the existing timeout preset. If the watchdog is stopped, it defaults to 60 seconds at second resolution; if running, it preserves hardware timeout and marks `WDOG_HW_RUNNING`.

## Dependencies

- Linux I2C/SMBus byte-data, hwmon modern API, watchdog framework, jiffies, bit operations, and devm resource management.
- Relies on the controller's paged register model, where the high byte of the logical register selects a page.

## Integration points

- Registers as an `I2C_CLASS_HWMON` driver with class detection at address `0x73`.
- Uses `devm_hwmon_device_register_with_info()` instead of legacy per-attribute sysfs declarations.
- Registers the integrated watchdog via `devm_watchdog_register_device()`.
- Exposes alarm clearing through standard hwmon writable alarm attributes.

## Risks

- `fts_update_device()` has no explicit mutex, so concurrent sysfs reads/writes can interleave cache updates and page-selected I2C accesses.
- The ready-bit comment and boolean assignment are easy to misread; if the device-status semantics change, the driver may return `-EAGAIN` incorrectly.
- Page selection before every access assumes no external master changes the selected page between write and read.
- Writable alarm attributes only accept `0`; user space expecting write-one-to-clear semantics will receive `-EINVAL`.
- PWM auto-channel reporting depends on `fan_source` being within `BITS_PER_LONG`; invalid or absent fan sources are reported as zero.

## Test/build signals

- Build should confirm modern hwmon channel macros and watchdog framework usage compile together.
- Detection/probe validation should read revision, detect registers, and device ID at address `0x73`.
- Runtime tests should read all declared temp/fan/pwm/in channels, verify absent fans report fault and zero source mask, clear fan/temp alarms by writing `0`, and confirm watchdog timeout/start/stop behavior for second and minute resolutions.
