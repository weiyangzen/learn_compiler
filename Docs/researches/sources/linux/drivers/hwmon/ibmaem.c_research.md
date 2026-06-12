# Research: sources/linux/drivers/hwmon/ibmaem.c

## Purpose

`ibmaem.c` implements the IBM Active Energy Manager hwmon driver for selected IBM System x servers. It discovers AEM firmware instances through IPMI, creates one platform/hwmon device per firmware instance, and exposes energy, computed average power, temperature, and power-cap related readings through sysfs hwmon attributes.

The driver supports two firmware generations. AEM1 exposes one energy counter and one computed average power channel. AEM2 adds a second energy/power channel, exhaust temperature channels, and power capping/auxiliary power registers.

## Important APIs and Data Structures

- `struct aem_ipmi_data` stores the IPMI user, address, transmit message, receive buffer metadata, completion, and BMC device pointer used for synchronous command/response transactions.
- `struct aem_data` is the per-AEM-instance state: firmware version, module handle, platform device, hwmon device, IPMI state, cached energy/temp/power-cap arrays, sysfs attribute storage, lock, response buffer, and generation-specific update callback.
- `struct aem_ro_sensor_template` and `struct aem_rw_sensor_template` describe dynamically created sysfs attributes.
- `struct aem_driver_data` owns the global AEM instance list, IPMI SMI watcher callbacks, and IPMI receive handler.
- `aem_init_ipmi_data()`, `aem_send_message()`, and `aem_msg_handler()` are the IPMI transport layer.
- `aem_read_sensor()` reads an AEM register by issuing `AEM_ELEMENT_CMD` with `AEM_READ_REGISTER` and validates completion code, response length, and IBM IANA ID.
- `aem1_ro_sensors`, `aem1_rw_sensors`, `aem2_ro_sensors`, and `aem2_rw_sensors` define the exported hwmon attributes.
- Module entry points register and unregister an IPMI SMI watcher through `ipmi_smi_watcher_register()` and `ipmi_smi_watcher_unregister()`.

## Control Flow

Initialization registers the IPMI SMI watcher. When a BMC interface appears, `aem_register_bmc()` creates a temporary IPMI user, probes for AEM2 instances first with `AEM_FW_INSTANCE_CMD`, and falls back to AEM1 discovery with `AEM_FIND_FW_CMD` if no AEM2 device is found.

For each discovered instance, `aem_init_aem1_inst()` or `aem_init_aem2_inst()` allocates `struct aem_data`, assigns an IDA id, creates a platform device named `aem`, initializes an IPMI user for that instance, registers a legacy hwmon device, allocates a reusable response buffer, and calls `aem*_find_sensors()` to create sysfs files.

Sensor reads are mostly pull based. AEM1 and AEM2 update callbacks cache energy, temperature, and power-cap values under `data->lock` and obey `REFRESH_INTERVAL` for cached updates. Energy and average power reads are special: `aem_show_power()` samples an energy register, sleeps for the configured interval, samples again, and derives average power from the energy delta and elapsed nanoseconds.

Removal is driven by IPMI SMI watcher callbacks and module exit. `aem_bmc_gone()` and `aem_exit()` walk the global list and call `aem_delete()`, which removes attributes, unregisters hwmon and platform devices, destroys the IPMI user, frees the response buffer, and releases the IDA id.

## Dependencies

- Linux IPMI core: `ipmi_create_user`, `ipmi_request_settime`, SMI watcher callbacks, and receive messages.
- hwmon sysfs registration through the legacy `hwmon_device_register()` API plus explicit `device_create_file()` attributes.
- Platform device APIs for one child device per AEM firmware instance.
- Kernel synchronization: completions for IPMI replies, mutexes for instance state, jiffies cache timing, and IDA allocation.
- Big-endian conversion helpers for firmware register payloads.
- DMI module aliases limit autoloading to known IBM server products.

## Integration Points

- Exports hwmon attributes such as `energy*_input`, `power*_average`, `power*_average_interval`, `temp*_input`, and `power_cap`.
- Depends on BMC firmware using IBM IANA ID `0x4D4F00`, AEM netfn `0x2E`, and known AEM module type id `0x0001`.
- Uses platform devices named `aem` only as containers for per-instance hwmon state; discovery is IPMI-driven, not platform-bus enumerated.
- BMC hotplug/loss is integrated through `ipmi_smi_watcher`, so sensors appear and disappear with IPMI interfaces.

## Risks

- IPMI transactions are synchronous and rely on one outstanding message per `aem_ipmi_data`; incorrect concurrent use would corrupt receive state. The driver serializes sensor reads with `data->lock`.
- Several call sites ignore `aem_send_message()` return values and then wait for completion, which can turn immediate send failures into timeouts.
- `aem_show_power()` sleeps while holding the instance mutex, so reads of average power block other sensor reads for at least the configured averaging interval.
- The power calculation uses unsigned energy deltas; counter wrap or firmware reset between samples could produce misleading power readings.
- Manual sysfs attribute creation/removal requires careful name tracking; partial creation failures are handled by `aem_remove_sensors()`.
- AEM2 discovery rejects unknown major versions, so newer firmware generations require driver updates.

## Test and Build Signals

- Build coverage depends on the Linux hwmon, IPMI, and platform-device APIs being available in the configured kernel.
- Runtime smoke signals are `dev_info()` messages reporting `Found AEM v<major>.<minor> at <handle>`.
- Functional tests require supported IBM hardware or IPMI emulation that implements the AEM commands.
- Useful manual checks are presence of expected hwmon files, stable energy counter reads, nonzero computed `power*_average`, valid temperature scaling in millidegrees, and cleanup after BMC removal or module unload.
