# Research: sources/linux/drivers/hwmon/nzxt-kraken2.c

## Purpose
This HID hwmon driver supports NZXT Kraken X42/X52/X62/X72 coolers. It listens for asynchronous status HID reports and exposes coolant temperature, fan speed, and pump speed as read-only hwmon attributes.

## Important APIs/data structures
- `struct kraken2_priv_data` stores the HID device, hwmon device, cached coolant temperature, cached fan/pump RPM, and update timestamp.
- `kraken2_raw_event()` parses report id `0x04`, decodes temperature and big-endian RPM fields, and refreshes the timestamp.
- `kraken2_read()` rejects stale data after `STATUS_VALIDITY` seconds and returns cached hwmon values.
- `kraken2_chip_info` exposes one temperature channel and two fan channels with labels.

## Control flow
Probe allocates state, initializes the timestamp to stale, parses and starts HID with hidraw enabled, opens the device so raw events arrive, and registers hwmon. The device pushes reports about twice per second; raw-event parsing updates cached values, while sysfs reads simply validate freshness and return the last parsed fields. Remove unregisters hwmon and stops HID I/O.

## Dependencies
The driver depends on the HID subsystem, USB HID id matching, hidraw compatibility, hwmon, jiffies freshness checks, and unaligned big-endian helpers.

## Integration points
It binds to USB vendor/product `0x1e71:0x170e` through a `hid_driver`, registers late with `late_initcall()` so the HID bus is available when built-in, and keeps hidraw available for existing userspace tools. HWMON names the device `kraken2`.

## Risks
The hardware does not answer Get_Report requests for status, so data is unavailable until asynchronous reports arrive and becomes stale if reports stop. The report parser assumes the documented byte layout once size and report id match. There is no locking around cached values, relying on simple aligned scalar updates and hwmon tolerance for transient snapshots.

## Test/build signals
Build signals require HID and hwmon support. Runtime signals include HID probe/open success, regular report id `0x04` traffic, `temp1_input` in millidegrees C, fan/pump RPM labels and values, stale reads returning `-ENODATA` after missed reports, and hidraw continuing to function.
