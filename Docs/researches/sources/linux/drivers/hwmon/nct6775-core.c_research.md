# Research: sources/linux/drivers/hwmon/nct6775-core.c

## Purpose

`nct6775-core.c` is the shared hwmon core for Nuvoton NCT6106, NCT6116, NCT6775, NCT6776, NCT6779, and NCT679x compatible chips. It contains the per-chip register tables, conversion logic, cache refresh logic, dynamic sysfs attribute generation, and common probe routine used by the platform and I2C frontends.

The core is transport-independent. Platform and I2C drivers provide a populated `struct nct6775_data` plus a `regmap_config`; this file initializes the regmap, fills chip-specific table pointers, discovers active sensors, and registers hwmon sysfs groups.

## Important APIs and Data Structures

The primary external APIs are:

- `nct6775_probe()`, the shared probe entry for transport drivers.
- `nct6775_update_device()`, the cached refresh routine used by sysfs show callbacks and exported for platform PM.
- `nct6775_reg_is_word_sized()`, used by transport regmap callbacks to decide whether a register is one or two bytes.
- `nct6775_show_alarm()`, `nct6775_show_beep()`, and `nct6775_store_beep()`, exported so frontend-specific attributes can reuse common alarm/beep handling.

`struct nct6775_data` is defined in `nct6775.h` and is filled heavily here. It holds chip kind, register table pointers, scaling tables, presence masks, cached values, conversion callbacks, locks, transport hooks, and dynamic attribute groups.

The core uses `struct sensor_device_template`, `struct sensor_device_attr_u`, and `struct sensor_template_group` to generate repeated sysfs attributes. Templates cover voltage, fan, temperature, TSI temperature, and PWM/Smart Fan controls.

## Control Flow

`nct6775_probe()` starts by creating a regmap using the caller's transport-specific `regmap_config`, initializing the cache lock, setting a chip name, and selecting a default voltage scaling table. A large `switch (data->kind)` assigns channel counts, fan conversion callbacks, temperature label masks, alarm/beep bit maps, and register table pointers for each chip family.

After table selection, the probe discovers available temperature inputs. It reads configured temperature source registers, tracks unused monitoring slots, optionally assigns fan-control temperature sources into free monitoring registers, maps fixed sources to stable temp indices, maps other sources dynamically, adds alternate registers when enabled, and detects active TSI temperature registers by checking for nonzero readings.

The probe then initializes hardware monitoring with `nct6775_init_device()`, runs the frontend-specific `driver_init()` hook if present, initializes fan dividers/minimums, creates dynamic attribute groups, optionally adds TSI temperature attributes after normal temperatures, and calls `devm_hwmon_device_register_with_groups()`.

Runtime sysfs reads call `nct6775_update_device()`. The function refreshes cached data if older than 1.5 seconds or invalid. It reads fan dividers, voltages and limits, fan RPM/minimum/pulse data, PWM mode and limits, temperatures and offsets, TSI temperatures, alarm registers, and beep registers under `update_lock`. Many show callbacks only format this cache; store callbacks update the cache and write the related register under the same lock.

## Dependencies

The core depends on the hwmon framework, hwmon sysfs helpers, regmap, mutexes, jiffies, bit operations, nospec index hardening, and `lm75.h` temperature conversion macros. It includes `nct6775.h` for the shared data structure and exported prototypes.

The core exports symbols in namespace `HWMON_NCT6775`, which the platform and I2C frontend modules import.

## Integration Points

The main integration boundary is `struct nct6775_data`. Frontends set `kind`, transport-specific `driver_data`, optional `driver_init`, and read-only behavior, then call `nct6775_probe()`. The regmap callbacks supplied by frontends call back into `nct6775_reg_is_word_sized()` so word-sized accesses are consistent with the core's register tables.

The sysfs surface integrates with standard hwmon names: `in*`, `fan*`, `temp*`, `pwm*`, `beep`, intrusion attributes supplied by the platform frontend, and TSI temperature labels. Smart Fan controls expose target temperatures, target fan speeds, tolerances, step timings, weighted temperature selection, and automatic PWM trip points.

## Risks

The largest risk is table correctness. A wrong register pointer, count, alarm bit, or word-size rule can corrupt unrelated hardware state or expose misleading readings. This is amplified because one core handles many chip variants with overlapping but non-identical register layouts.

Attribute visibility depends on positional assumptions: each `*_is_visible()` function divides the attribute index by a fixed template count. Any template insertion or reordering must update the visibility logic and comments together.

Fan divider adjustment can rewrite divider and minimum-limit registers while refreshing data. The locking is explicit, but errors in conversion or divider preservation can change alarm thresholds.

Read-only frontends rely on `nct6775_attr_mode()` and dummy writes in the transport layer. Store callbacks still execute in the core, so read-only behavior must remain consistently enforced at attribute creation and transport write level.

## Test and Build Signals

The file declares `MODULE_DESCRIPTION("Core driver for NCT6775F and compatible chips")`, exports core symbols, and has no standalone module init; it is built for use by frontend modules. Build validation should compile it with both platform and I2C frontends because they exercise direct I/O, WMI, and SMBus regmap callbacks.

Runtime validation needs real hardware or a register-level harness. Strong signals include correct hwmon group creation for each chip kind, no missing NULL terminators in `data->groups`, stable cache refreshes, correct hiding of absent fans/PWMs/temps, successful TSI augmentation, correct read-only permissions for I2C, and safe round-trip writes for voltage limits, fan minimums, temperature limits, beep bits, and PWM/Smart Fan settings.
