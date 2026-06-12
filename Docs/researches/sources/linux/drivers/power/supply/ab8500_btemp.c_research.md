# Research: sources/linux/drivers/power/supply/ab8500_btemp.c

## Purpose

This file implements the AB8500 battery-temperature power-supply driver. It identifies the battery through BAT_CTRL resistance, monitors battery temperature through a thermal zone, tracks hardware BTEMP events, and exposes presence/online/temperature through the power-supply class.

## Important APIs/Data Structures

- `struct ab8500_btemp` stores device state, parent AB8500 pointer, thermal zone, BAT_CTRL IIO channel, fuel-gauge pointer, shared `ab8500_bm_data`, event flags, temperature ranges, workqueue, delayed work, and initialization state.
- `struct ab8500_btemp_events` records battery removal, thermal threshold, and charger connection events.
- `ab8500_btemp_get_batctrl_res()` coordinates with the AB8500 fuel gauge instant-current API while sampling the `bat_ctrl` IIO channel.
- `ab8500_btemp_periodic_work()` identifies the battery, reads and filters temperature, notifies the power-supply core, and reschedules itself.
- `ab8500_btemp_get_property()` exposes `PRESENT`, `ONLINE`, and `TEMP`.

## Control Flow

Probe allocates state, attaches the global AB8500 battery-management data, obtains the parent AB8500 pointer, looks up the `battery-thermal` thermal zone, gets the `bat_ctrl` IIO channel, initializes delayed work, reads the hardware high-temperature threshold register, registers the `ab8500_btemp` power supply, requests named threaded IRQs, stores driver data, links the instance into a local list, and registers as a component.

Component bind creates a workqueue and starts immediate periodic measurement. The periodic worker identifies the battery once via BAT_CTRL resistance and fuel-gauge current measurement, reads the thermal zone in millicelsius, converts to Celsius, filters sudden changes, notifies on changes, and schedules the next read using the charging or non-charging interval from `ab8500_bm_data`. IRQ handlers update event flags for battery removal and hardware temperature thresholds, then call `power_supply_changed()`.

External power changes scan all power supplies that supply `ab8500_btemp`; AC/USB presence toggles charger-connection flags and starts periodic measurement when a charger appears.

## Dependencies

The driver depends on the AB8500 MFD APIs, `abx500_get_register_interruptible()`, chip-revision helpers, the thermal framework, IIO consumer API, power-supply core, workqueues, component framework, named platform IRQs, and the AB8500 fuel-gauge API declared in `ab8500-bm.h`.

## Integration Points

The power-supply name is `ab8500_btemp`, and it declares supplicants `ab8500_chargalg` and `ab8500_fg`. The charge algorithm consumes its temperature and presence data by scanning supplied power supplies. Battery identification uses `ab8500_fg_get()` and instant-current functions supplied by the fuel-gauge driver. Hardware temperature limits come from AB8500 charger registers and chip-revision conditionals.

## Risks

`ab8500_btemp_read_batctrl_voltage()` uses a static previous ADC value shared across instances. The local list receives entries but remove only deletes the component and does not remove the list node in this file. Battery identification failures only warn in the periodic worker, so later temperature reporting can continue with an unknown battery. On older AB8500 revisions, hardware BTEMP events are treated as unreliable, making thermal-zone polling the primary signal. The workqueue is created only at component bind, so external callbacks before bind must not assume it exists.

## Test/Build Signals

With `CONFIG_AB8500_BM`, this source builds into the AB8500 object group. Runtime signals include deferred probe until `battery-thermal` is available, successful `bat_ctrl` IIO lookup, successful registration of the `ab8500_btemp` power supply, named IRQ requests for `BAT_CTRL_INDB`, `BTEMP_LOW`, `BTEMP_HIGH`, `BTEMP_LOW_MEDIUM`, and `BTEMP_MEDIUM_HIGH`, and periodic temperature updates at charging/non-charging intervals.
