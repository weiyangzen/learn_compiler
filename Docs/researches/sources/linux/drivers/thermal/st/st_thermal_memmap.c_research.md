# Research: sources/linux/drivers/thermal/st/st_thermal_memmap.c

## Purpose
Implements the memory-mapped STi thermal frontend using the shared ST thermal core. It describes STiH407 register fields, initializes an MMIO regmap, controls sensor power bits, programs critical threshold interrupts, and registers the frontend platform driver.

## Important APIs/data structures
- Register offsets for STIH416 MPE thermal configuration/status/threshold/interrupt registers.
- `st_mmap_thermal_regfields[]` maps core regfield IDs to MMIO bit ranges.
- IRQ handler `st_mmap_thermal_trip_handler()` updates the thermal zone.
- Frontend ops: `st_mmap_power_ctrl()`, `st_mmap_alloc_regfields()`, `st_mmap_regmap_init()`, `st_mmap_register_enable_irq()`, and `st_mmap_enable_irq()`.
- Compatible data `st_407_cdata` supplies regfields, ops, calibration value, temperature adjustment, and critical temperature.

## Control flow
- Probe delegates to `st_thermal_register()` with the memmap OF match table.
- Core registration calls `st_mmap_regmap_init()` to map MMIO and create the regmap, then `st_mmap_alloc_regfields()` for threshold/interrupt fields.
- If IRQ registration is available, `st_mmap_register_enable_irq()` requests a rising-edge threaded IRQ and calls `st_mmap_enable_irq()`.
- IRQ enable writes the high interrupt threshold after undoing the temperature adjustment and enables the interrupt bit.
- Power control updates `THERMAL_PDN | THERMAL_SRSTN` together as required by hardware.
- Remove delegates to `st_thermal_unregister()`.

## Dependencies
- Shared ST core APIs from `st_thermal.h`/`st_thermal.c`.
- Linux MMIO regmap, platform resources, IRQ threading, OF match, and thermal framework through the core.
- Device-tree compatible: `st,stih407-thermal`.

## Integration points
- Registers platform driver `st_thermal_mmap`.
- Uses `st_thermal_pm_ops` exported by the core for suspend/resume.
- Thermal-zone and hwmon registration are performed by the core after frontend setup.

## Risks
- Critical threshold is programmed in raw adjusted units; mismatch between `crit_temp` and `temp_adjust_val` would misprogram hardware.
- Power control requires simultaneous bit updates; alternate write sequences could violate hardware requirements.
- IRQ handler only notifies the thermal framework; it relies on core/frontend state for any further policy.

## Test/build signals
- Build is controlled by `CONFIG_ST_THERMAL_MEMMAP`, which selects `CONFIG_ST_THERMAL`.
- Probe success validates MMIO mapping, regmap creation, regfield allocation, clock acquisition through the core, IRQ request, and thermal-zone registration.
- Runtime validation includes a threshold IRQ causing `thermal_zone_device_update()` and suspend/resume via shared PM ops.
