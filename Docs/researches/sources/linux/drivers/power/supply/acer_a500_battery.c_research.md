# Research: sources/linux/drivers/power/supply/acer_a500_battery.c

## Purpose

`acer_a500_battery.c` is a platform battery driver for the Acer Iconia Tab A500. It exposes EC-backed battery measurements through the Linux power-supply class, using a parent-provided `KB930` regmap and periodic polling to notify capacity changes.

## Important APIs and Data Structures

- `struct a500_battery` stores the delayed polling work, registered `power_supply`, parent EC `regmap`, and cached capacity.
- `ec_data[]` maps EC register offsets to power-supply properties: capacity, voltage, current, design capacity, and temperature.
- `a500_battery_properties[]` lists exported properties: capacity, full design charge, current, presence, status, technology, temperature, and voltage.
- `a500_battery_desc` defines the `ec-battery` power supply and uses `a500_battery_get_property()` plus `power_supply_changed` for external power changes.
- `a500_battery_pm_ops` cancels polling on suspend and restarts it on resume.

## Control Flow

Probe allocates driver state, stores it as platform data, binds the power-supply fwnode to the parent fwnode, fetches the parent regmap named `KB930`, registers the battery power supply, initializes delayed polling, and schedules the first poll after one second.

Property reads either return computed state or read a mapped EC register. Capacity is cached and clamped to 100. Presence is derived from the design-capacity register because the EC returns zero there when the battery is disconnected. Voltage, current, and charge values are converted from base EC units to micro-units by multiplying by 1000; temperature is converted from deci-Kelvin to deci-Celsius by subtracting 2731.

Status is inferred from cached capacity and `power_supply_am_i_supplied()`: below 100 percent it reports charging if externally supplied, otherwise discharging; at 100 percent it reports full.

The polling worker refreshes capacity every 30 seconds and calls `power_supply_changed()` only when the cached capacity changes. Remove and suspend cancel the delayed work synchronously; resume schedules polling again after one second.

## Dependencies

- Parent device must provide a regmap named `KB930`.
- Linux power-supply class for property registration, external supply detection, and uevents.
- Platform-driver binding by the name `acer-a500-iconia-battery`.
- Workqueue support for periodic polling.

## Integration Points

- Registers `ec-battery` as a `POWER_SUPPLY_TYPE_BATTERY`.
- Uses the parent firmware node for battery configuration association.
- Uses `power_supply_am_i_supplied()` to infer charging/discharging state from other registered supplies.
- Provides module alias `platform:acer-a500-iconia-battery`.

## Risks

- If the parent EC regmap is missing or not named `KB930`, probe fails with `-EINVAL`.
- Capacity is the only polled field; changes in other EC fields rely on userspace property reads or external power notifications.
- Presence depends on the design-capacity register behavior, so EC firmware changes could break detection.
- Error mapping in `a500_battery_get_property()` returns `-ENODATA` for any register-read failure after the switch, losing the original regmap error.
- The EC unit conversion assumes fixed units for all supported firmware revisions.

## Test and Build Signals

- Built by `obj-$(CONFIG_BATTERY_ACER_A500) += acer_a500_battery.o` in `sources/linux/drivers/power/supply/Makefile`.
- Runtime smoke tests should confirm `ec-battery` appears, register-backed properties read correctly, temperature/voltage/current units match power-supply expectations, capacity clamps at 100, unplugged battery maps to `PRESENT=0`, and suspend/resume stops and restarts polling.
