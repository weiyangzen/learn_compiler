# Research: sources/linux/drivers/hwmon/fschmd.c

## Purpose

`fschmd.c` is a merged Fujitsu Siemens I2C hwmon driver for Poseidon, Hermes, Scylla, Heracles, Heimdall, Hades, and Syleus system-monitoring chips. It exposes voltages, temperatures, fans, alert LED control, and an integrated watchdog character device.

## Important APIs/data structures

- `normal_i2c` scans address `0x73`.
- `enum chips { fscpos, fscher, fscscy, fschrc, fschmd, fschds, fscsyl }` selects register maps and sensor counts.
- Static register tables map each chip kind to voltage, fan, temperature, watchdog, and limit registers; count tables specify channel availability.
- `struct fschmd_data` stores the I2C client, hwmon device, update and watchdog locks, watchdog miscdevice and kref state, chip kind, cached register values, and sensor arrays for up to 6 voltages, 11 temperatures, and 7 fans.
- DMI-derived globals (`dmi_mult`, `dmi_offset`, `dmi_vref`) provide board-specific voltage scaling on supported FSC systems.
- Watchdog helpers (`watchdog_set_timeout`, `watchdog_trigger`, `watchdog_stop`, file operations, and ioctl handling) implement a legacy miscdevice watchdog interface.

## Control flow

`fschmd_detect()` requires SMBus byte-data support, reads three identification bytes, matches strings such as `PEG`, `HER`, `SCY`, `HRC`, `HMD`, `HDS`, or `SYL`, and fills the I2C board type.

`fschmd_probe()` allocates data with kref-managed lifetime, initializes locks and watchdog list state, handles hardwired Poseidon temp limits, optionally reads OEM DMI type 185 voltage scaling for `fscher` and newer chips, reads fixed revision/control/watchdog registers, then manually creates sysfs files for alert LED, voltages, temperatures, and fans. It skips unsupported Poseidon attributes and disabled Syleus sensors. After hwmon registration, it attempts to register a watchdog miscdevice on a sequence of minors while holding `watchdog_data_mutex`, adds the device to the global watchdog list, and sets a default timeout.

`fschmd_update_device()` refreshes all available sensor readings every two seconds. It reads temp values/status/limits, resets cleared temperature alarms by writing status back when the alarm condition is gone, reads fan speeds/status/ripple/minimums, resets cleared fan alarms when speed returns, and reads voltage registers. Sysfs stores update temperature limits, fan dividers, PWM auto point minimums, and alert LED state under the update lock.

Remove deregisters watchdog and hwmon resources, removes all sysfs files, marks the client gone for open watchdog file handles, and drops the kref.

## Dependencies

- Linux I2C/SMBus byte-data, hwmon-sysfs, sysfs, DMI, miscdevice, watchdog UAPI, user-copy helpers, mutexes, krefs, and jiffies.
- Depends on FSC-specific DMI records for accurate voltage scaling on newer chip families, with built-in defaults as fallback.
- Uses global watchdog data structures because miscdevice open cannot directly recover per-client data.

## Integration points

- Registers as an `I2C_CLASS_HWMON` driver with address scanning and ID table support.
- Exposes hwmon sysfs files for board monitor sensors and an `alert_led` control.
- Registers a legacy `/dev/watchdog*` miscdevice implementing common watchdog ioctls and magic-close behavior controlled by `nowayout`.
- Uses DMI data to integrate board-specific voltage conversion into generic hwmon `in*_input` files.

## Risks

- Manual sysfs creation/removal loops include chip-specific skip logic; remove attempts broad cleanup for attributes that may not have been created.
- Watchdog lifetime is complex: open file handles can outlive I2C detach, so kref/list/client-null handling must remain correct.
- The watchdog uses `mutex_trylock()` in open to avoid a miscdevice registration deadlock; callers may see `-ERESTARTSYS`.
- Voltage scaling defaults may be wrong if required DMI records are missing or malformed.
- Alarm reset behavior writes status registers during read refresh, which is intentional but can surprise code expecting read-only polling.

## Test/build signals

- Build should validate the combination of hwmon, DMI, miscdevice, and watchdog APIs.
- Runtime detection should log the FSC chip name and revision, create sensor files matching the chip count tables, and either register a watchdog minor or warn that no minor is free.
- Functional tests should read sensors, clear temp/fan alarm conditions, toggle `alert_led`, exercise watchdog keepalive/timeout/magic-close paths, and detach while watchdog is open to confirm cleanup behavior.
