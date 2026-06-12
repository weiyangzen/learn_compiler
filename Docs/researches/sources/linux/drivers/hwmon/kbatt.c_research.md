# Research: sources/linux/drivers/hwmon/kbatt.c

## Purpose
`kbatt.c` is an auxiliary-bus hwmon driver for the KEBA battery monitoring controller FPGA IP core. It reports a single voltage-minimum alarm representing whether the monitored battery fails a load test.

## Important APIs and Data Structures
- Register constants define control and status offsets plus `KBATT_CONTROL_BAT_TEST` and `KBATT_STATUS_BAT_OK`.
- `KBATT_MAX_UPD_INTERVAL` throttles active tests to once every 10 seconds; `KBATT_SETTLE_TIME_US` waits 100 ms after enabling the test load.
- `struct kbatt` stores an MMIO base, mutex, next update jiffies, and cached alarm state.
- `kbatt_hwmon_ops` exposes `.read` and `.is_visible` for one `hwmon_in` channel with `HWMON_I_MIN_ALARM`.

## Control Flow
Probe obtains the parent KEBA auxiliary-device container, allocates state, initializes the mutex, maps the auxiliary I/O resource with `devm_ioremap_resource()`, and registers a hwmon device named `kbatt`. Reads call `kbatt_alarm()`, which locks, performs a fresh battery load test only if the cache expired, writes the test bit, sleeps for the settle interval, reads the status bit, caches alarm true when `BAT_OK` is absent, disables the load, advances `next_update`, unlocks, and returns the cached state.

## Dependencies
- Auxiliary bus and `struct keba_batt_auxdev` from `linux/misc/keba.h`.
- MMIO accessors `ioread8()` and `iowrite8()`.
- hwmon `with_info`, mutexes, jiffies, and `fsleep()`.

## Integration Points
- Auxiliary ID is `keba.batt`; driver name and hwmon name are `kbatt`.
- The parent KEBA MFD/auxiliary provider supplies the I/O resource.
- The hwmon ABI exposes only `in1_min_alarm`, read-only.

## Risks
- Each uncached read actively loads the battery for 100 ms; cache throttling is important to avoid excessive battery stress.
- If the status register semantics or resource layout change, the single alarm can be inverted or meaningless.
- A failed read path is not modeled; MMIO reads are assumed valid once mapped.
- The driver depends on the parent auxiliary device for exclusive resource ownership.

## Test and Build Signals
- Build requires auxiliary bus, KEBA misc headers, hwmon, IO, delay, and mutex support.
- Runtime tests should verify alarm polarity, 10-second caching, load-off cleanup after reads, and correct behavior when the parent resource cannot be mapped.
